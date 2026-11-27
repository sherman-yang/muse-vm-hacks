# Quick start

Five steps take a bare Muse VM to SSH access over Tailscale. A sixth,
optional step puts an OpenAI-compatible API in front of the VM's
agent. Muse does the work on the VM; you do these steps.

You need a Muse VM you can chat with, and Tailscale signed in on the
computer you will connect from.

## Step 1. Save the Tailscale policy

Do this first. The VM joins your tailnet with the tag `tag:muse`, and
Tailscale refuses a tag that the policy does not define.

1. In the Tailscale admin console, open **Access controls**.
2. Replace the policy with the one below.
3. Put your Tailscale login in place of `your-own-login@example.com`
   (it appears twice).
4. Save.

```jsonc
{
	"tagOwners": {
		"tag:muse": ["autogroup:member"],
	},

	"grants": [
		// your computers <-> your computers
		{"src": ["autogroup:member"], "dst": ["autogroup:self"], "ip": ["*"]},
		// your computers -> Muse VMs: SSH and the API Bridge
		{"src": ["autogroup:member"], "dst": ["tag:muse"], "ip": ["tcp:22", "tcp:8080"]},
	],

	"ssh": [
		// your computers -> Muse VMs
		{
			"action": "accept",
			"src":    ["autogroup:member"],
			"dst":    ["tag:muse"],
			"users":  ["autogroup:nonroot", "root"],
		},
		// your computers -> your own computers (Tailscale's default rule)
		{
			"action": "check",
			"src":    ["autogroup:member"],
			"dst":    ["autogroup:self"],
			"users":  ["autogroup:nonroot", "root"],
		},
	],

	"tests": [
		// you can reach the VM
		{
			"src":    "your-own-login@example.com",
			"accept": ["tag:muse:22", "tag:muse:8080"],
		},
		// the VM can reach nothing
		{
			"src":  "tag:muse",
			"deny": ["tag:muse:22", "your-own-login@example.com:22"],
		},
	],
}
```

With this policy your computers can reach the VM, and the VM can
reach nothing on your tailnet. Tailscale runs the `tests` on every
save and refuses a policy that would let the VM out.

The policy above fits a tailnet that has only your own devices, none
of them tagged. If yours has tagged or shared devices, or rules you
wrote yourself, do not replace it: add the `tag:muse` pieces to it,
following "Security" in [README.md](README.md).

You do this step once. More VMs later join with the same tag.

## Step 2. Turn on two Muse settings

In the Muse app or web UI, go to **Settings > Permissions > Direct
network protocols** and turn on:

- **Other TCP connections**
- **External DNS lookups**

## Step 3. Send the setup prompt to Muse

1. Open [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) and copy the block.
2. To name the VM something other than `muse-vm`, change the
   hostname line in the block.
3. Send the block to Muse in chat.

## Step 4. Answer Muse three times

Muse stops and waits for you at three points:

1. It asks whether the policy is saved. Say yes.
2. It gives you a login link. Open it and approve the VM.
3. A burst of "wants to connect" prompts appears. Approve them. The
   set is finite, and the prompts stop.

Muse tells you when the setup has passed its checks.

## Step 5. Log in

From your computer:

```bash
ssh root@muse-vm
```

If the name does not resolve, run `tailscale status` and use the
VM's `100.x.y.z` address instead.

## Step 6 (optional). Use the VM's agent as an API

When the setup is done, Muse asks whether you want the API Bridge.
Say yes, and Muse sets it up.

Get the key. Muse does not print it in chat; read it over SSH:

```bash
cat /home/hatch/bridge/token
```

Use these settings in any program that takes an OpenAI-compatible
API:

| Setting | Value |
|---|---|
| Base URL | `http://muse-vm:8080/v1` |
| API key | the key you just read |
| Model | `muse` |

Try it:

```bash
curl http://muse-vm:8080/v1/chat/completions \
  -H "Authorization: Bearer $MUSE_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "muse", "messages": [{"role": "user", "content": "Say hello."}]}'
```

Good to know:

- Every request is a full Muse agent turn. It takes several seconds
  at least, requests are served one at a time, and each one spends
  your normal Muse usage.
- A key is as powerful as chat access to the agent: the agent follows
  the instructions in a request and can run commands on the VM. Keep
  keys private.
- To give each device its own key, run on the VM
  `HOME=/home/hatch /home/hatch/bridge/bin/bridge-key add <name>`,
  and retire the first key with `... bridge-key revoke initial`.
- Limits, key management, and upgrades are in
  [INSTALL.md](INSTALL.md) section 11.

## More VMs

Repeat steps 2 to 5 on each VM, with a different hostname in step 3.

## Remove a VM

Delete it under **Machines** in the Tailscale admin console. Its
access ends at once.

## If something is wrong

Run the health check on the VM. It names the part that is not right:

```bash
/home/hatch/scripts/doctor.sh
```

`doctor.sh --fix` attempts the repairs. The rebuild checklist is
[INSTALL.md](INSTALL.md) section 9.
