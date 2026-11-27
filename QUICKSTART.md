# Quick start

The short path from a bare Muse VM to SSH access over Tailscale and,
if you want it, an OpenAI-compatible API in front of the VM's agent.
Muse does the work on the VM; you do the steps below. Background is
in [README.md](README.md); the guide Muse follows is
[INSTALL.md](INSTALL.md).

## What you need

- A Muse VM you can chat with.
- A Tailscale account, and Tailscale installed and signed in on the
  device you will connect from.

## 1. Tailscale: save the policy (once per tailnet)

The VM joins your tailnet as `tag:muse`. The policy makes that tag
receive-only: your devices can reach the VM, and the VM can reach
nothing on the tailnet. Save it before the VM joins; Tailscale
refuses the tag until the policy defines it.

1. Open the Tailscale admin console and go to **Access controls**
   (the policy file editor).
2. Put the policy in:
   - **Your policy is still the untouched default:** replace all of
     it with the contents of
     [files/tailscale/policy.jsonc](files/tailscale/policy.jsonc).
   - **Your policy has rules of your own:** merge instead, following
     the four steps under "Security" in [README.md](README.md). The
     one change to existing rules: an accept rule with `"*"` as its
     source must use `"autogroup:member"` instead, because `*`
     includes tagged devices.
3. In the `tests` section, replace `your-own-login@example.com` with
   your Tailscale login.
4. Save. Tailscale runs the policy's tests and refuses the save if
   the VM's tag could still reach anything. If it refuses, a rule
   still has `"*"` as a source.

More VMs later need nothing here: the saved policy covers every
device with the tag.

## 2. Muse: allow the network protocols

In the Muse app or web UI, under **Settings > Permissions > Direct
network protocols**, turn on **Other TCP connections** and
**External DNS lookups**.

## 3. Send the setup prompt

1. Copy the block from [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md).
2. Edit its one line, the hostname (`muse-vm` by default; use a
   different name for each VM).
3. Send it to Muse in chat.

Muse stops three times and waits for you:

- to confirm the policy from step 1 is saved,
- to approve the VM's Tailscale login link in your browser,
- to approve a burst of "wants to connect" prompts when Tailscale
  first starts (it probes its relay servers; the set is finite).

## 4. Check it

From your own device:

```bash
tailscale status
```

```bash
ssh root@muse-vm
```

The first lists the VM; the second logs you in. If the name does not
resolve, use the VM's `100.x.y.z` address from `tailscale status`.
In the admin console, under **Machines**, the VM shows `tag:muse`.

On the VM, the health check names any layer that is not right:

```bash
/home/hatch/scripts/doctor.sh
```

It ends with `doctor: all layers healthy` when everything is in
place, including the tag.

## 5. The API Bridge (optional)

After the core setup, Muse asks whether you want the bridge. Say yes
and it sets it up. The bridge serves the OpenAI chat completions API
on port 8080 of the VM, reachable only over your tailnet.

### Get your keys

Muse does not print the key in chat. Read it yourself over SSH, then
give each device its own key and retire the default one:

```bash
cat /home/hatch/bridge/token
```

```bash
HOME=/home/hatch /home/hatch/bridge/bin/bridge-key add laptop
```

```bash
HOME=/home/hatch /home/hatch/bridge/bin/bridge-key revoke initial
```

```bash
HOME=/home/hatch /home/hatch/bridge/bin/bridge-key list
```

`add` prints the new key once; copy it then. `revoke initial` also
deletes the token file, so that key cannot come back. The
`HOME=/home/hatch` prefix makes the tool use the bridge's own
keyring whatever home directory your SSH login has.

### Call it

| Setting | Value |
|---|---|
| Base URL | `http://muse-vm:8080/v1` (your VM's hostname) |
| API key | a key from the step above |
| Model | `muse` |

With curl:

```bash
curl http://muse-vm:8080/v1/chat/completions \
  -H "Authorization: Bearer $MUSE_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "muse", "messages": [{"role": "user", "content": "Say hello."}]}'
```

With the OpenAI Python SDK:

```python
import os
from openai import OpenAI

client = OpenAI(base_url="http://muse-vm:8080/v1",
                api_key=os.environ["MUSE_KEY"])
reply = client.chat.completions.create(
    model="muse",
    messages=[{"role": "user", "content": "Say hello."}],
)
print(reply.choices[0].message.content)
```

Any program that takes an OpenAI-compatible base URL, key, and model
name works the same way. `GET /v1/models` lists the one model, and
`GET /health` answers without a key.

### What to expect

- **Speed.** Every request is a full Muse agent turn: expect several
  seconds at least, and set your client's timeout generously. The
  bridge gives up after 600 seconds with a 504.
- **One at a time.** Requests are served in order, not in parallel.
- **Usage.** Each request spends your normal Muse usage. The `usage`
  numbers in responses are always zero.
- **Streaming.** `"stream": true` is accepted, and the whole answer
  arrives in one chunk.
- **Parameters.** `messages`, `tools`, and `tool_choice` are passed
  to the agent. Others, such as `temperature` and `max_tokens`, are
  ignored.
- **Tools.** Tool calls come back to your client, which runs them and
  sends the results in a follow-up request, as with any
  OpenAI-compatible API.
- **Size.** A request body over 32 MiB is refused with 413.
- **Power.** The agent follows the instructions in a request and can
  do whatever it can do in chat, including running commands on the
  VM. A key is as powerful as chat access to this agent. Keep keys
  private, and be deliberate about pointing programs at the bridge
  that pass along text from elsewhere (web pages, documents, email).

## More VMs

Repeat steps 2 to 4 on each VM with its own hostname. Skip step 1.
Each VM has its own keys and its own base URL
(`http://<hostname>:8080/v1`). The VMs cannot reach each other or
any of your devices.

## Removing a VM

Delete it under **Machines** in the Tailscale admin console. Its
access ends at once.

## When something is wrong

- `/home/hatch/scripts/doctor.sh` names the failing layer;
  `doctor.sh --fix` attempts the mechanical repairs.
- If recovery after a reboot keeps failing, Muse tells you once in
  the main chat, with the doctor's findings.
- Bridge server log: `/home/hatch/.local/state/api-bridge/server.log`.
- The rebuild checklist is INSTALL.md section 9.
