中文：[QUICKSTART.zh-CN.md](QUICKSTART.zh-CN.md)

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

## Step 2. Switch two Muse settings to Ask

This screen is only in the Muse web app (in a browser on a computer)
and the Mac app. The iPhone and Android apps do not have it.

1. Open Settings from the menu icon at the bottom of the left rail.
2. Go to **Permissions > Manage permissions > Direct network
   protocols**.
3. Switch these two rows from **Deny** to **Ask**:
   - **Other TCP connections**
   - **External DNS lookups**

## Step 3. Send the setup prompt to Muse

1. Open [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) and copy the block.
2. Send the block to Muse in chat. Nothing in it needs editing.

## Step 4. Answer Muse four times

Muse stops and waits for you at four points:

1. It proposes a hostname for the VM on your tailnet, `muse-vm`
   by default. Keep it or give another, then confirm. Muse saves
   it on the VM and uses it from then on.
2. It asks whether the policy is saved. Say yes.
3. It gives you a login link. Open it and approve the VM.
4. A burst of "wants to connect" prompts appears. Approve them. The
   set is finite, and the prompts stop.

Muse tells you when the setup has passed its checks.

## Step 5. Log in

From your computer:

```bash
ssh root@muse-vm
```

If you chose another hostname in step 4, use it here and in step 6
in place of `muse-vm`. If the name does not resolve, run
`tailscale status` and use the VM's `100.x.y.z` address instead.

## Step 6 (optional). Use the VM's agent as an API

When the setup is done, Muse asks whether you want the API Bridge.
Say yes, and Muse sets it up. It starts with one key, named
`initial`. Muse does not print it in chat.

Run everything below from your own computer. The `ssh` commands
run on the VM; the `HOME=/home/hatch` in front of `bridge-key` is
needed because an SSH login's home directory is `/root`, not the
bridge's.

**1. Check that the bridge answers.** No key is needed for this:

```bash
curl http://muse-vm:8080/health
```

It prints `{"status": "ok"}`.

**2. Make a key for this computer.** `add` prints the new key once;
copy it then. Use a name that says which device holds it:

```bash
ssh root@muse-vm HOME=/home/hatch /home/hatch/bridge/bin/bridge-key add laptop
```

**3. Send a real request with that key:**

```bash
export MUSE_KEY='<the key from step 2>'
```

```bash
curl http://muse-vm:8080/v1/chat/completions \
  -H "Authorization: Bearer $MUSE_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "muse", "messages": [{"role": "user", "content": "Say hello."}]}'
```

A reply takes several seconds. HTTP 401 means the key is missing or
wrong.

**4. Retire the `initial` key** once your own key works. This also
deletes the token file that held it:

```bash
ssh root@muse-vm HOME=/home/hatch /home/hatch/bridge/bin/bridge-key revoke initial
```

```bash
ssh root@muse-vm HOME=/home/hatch /home/hatch/bridge/bin/bridge-key list
```

For each other device, repeat step 2 with its own name. To cut off
a device, `revoke` its name.

Use these settings in any program that takes an OpenAI-compatible
API:

| Setting | Value |
|---|---|
| Base URL | `http://muse-vm:8080/v1` |
| API key | the device's own key |
| Model | `muse` |

Good to know:

- Every request is a full Muse agent turn. It takes several seconds
  at least, requests are served one at a time, and each one spends
  your normal Muse usage.
- A key is as powerful as chat access to the agent: the agent follows
  the instructions in a request and can run commands on the VM. Keep
  keys private.
- Calling the VM's own tailnet address from inside the VM gets an
  empty reply. Use the bridge from your other devices.
- Limits, key management, and upgrades are in
  [INSTALL.md](INSTALL.md) section 11.

## More VMs

The saved policy already covers every VM that carries `tag:muse`,
so step 1 is not repeated. For each new VM:

1. In that VM's Muse web app, check the two settings from step 2
   and switch them to Ask if they are on Deny.
2. Send the setup prompt as in step 3.
3. When Muse proposes a hostname, give one no other VM uses, for
   example `muse-vm-2`. When it asks whether the policy is saved,
   say it already is. Then approve the login link and the
   connection prompts as in step 4.
4. Log in with `ssh root@muse-vm-2`.

Each VM has its own API Bridge, if you add one: its own base URL
(`http://muse-vm-2:8080/v1`) and its own keys. A key for one VM
does not work on another. In the commands of step 6, replace
`muse-vm` with the VM's hostname.

With the policy from step 1, the VMs cannot reach each other or
any of your devices. If your policy lets them reach each other, a
VM reaches another through `tailscaled`, not directly
([INSTALL.md](INSTALL.md) section 7):

- **The bridge:** on the VM, add `--proxy socks5h://localhost:1055`
  to the `curl` commands of step 6, with the other VM's hostname and
  key.
- **SSH:** `ssh root@muse-vm-2` works as it is. A host that runs its
  own SSH server, rather than Tailscale SSH, accepts the VM once you
  add the VM's public key, `/home/hatch/.ssh/id_tailnet.pub`, to that
  host's `authorized_keys`.

## Rename a VM

Either way works:

- **In the Tailscale admin console:** under **Machines**, open the
  menu to the right of the VM, choose **Edit machine name**, enter
  the new name, uncheck **Auto-generate from OS hostname**, and save.
  Then save the new name on the VM too, so that a rejoin uses it:

  ```bash
  ssh root@<new-name> "echo <new-name> > /home/hatch/.config/vm-tailscale/hostname"
  ```

- **On the VM**, from your own computer. This renames the VM and
  saves the new name in one step:

  ```bash
  ssh root@muse-vm "/home/hatch/bin/tailscale set --hostname=<new-name> && echo <new-name> > /home/hatch/.config/vm-tailscale/hostname"
  ```

Afterwards, use the new name everywhere: `ssh root@<new-name>` and
`http://<new-name>:8080/v1`. The bridge keys stay the same. The first
SSH login under the new name asks again whether to trust the VM's
host key; that is expected.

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
