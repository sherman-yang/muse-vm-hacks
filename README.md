# Muse VM: Nix + Tailscale SSH enablement

Give your Muse VM three things it doesn't ship with:

1. **The Nix package manager**, installed so that it survives VM
   reboots and replacements, allowing full access to nixpkgs
   instead of the limited apt packages available within the muse
   VM.
2. **Full Tailscale with SSH support**: the built-in Tailscale is
   a minimal client that cannot accept inbound connections. This
   installs the full upstream `tailscaled`, allowing SSH access
   to the VM from other devices on the same tailnet. The VM joins
   under a tag, and a required ACL policy makes it receive-only:
   your devices can reach it, and it can reach nothing on the
   tailnet.
3. **An OpenAI-compatible API endpoint** (optional): the API
   Bridge module exposes this VM's Muse agent over an
   OpenAI-compatible chat completions API on the tailnet, so
   programs and agents on your other devices can send requests
   to it. The agent asks during installation whether you want
   it configured.

## Quick start

[QUICKSTART.md](QUICKSTART.md) is the short step-by-step for the
person doing the setup: the Tailscale policy, the setup prompt, the
checks, and how to use the API Bridge. In outline:

Installation is performed by a Muse agent, not manually:

1. Copy the prompt block from [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md)
   and send it to Muse in chat. The block has one line to edit: the
   hostname the VM takes on your tailnet (`muse-vm` unless you
   change it; give each VM its own name if you set up several).
2. Muse clones this repository and follows [INSTALL.md](INSTALL.md).
3. The process pauses at four points for user action:
   - **Permissions settings.** In the Muse app or web UI, under
     Settings > Permissions, enable **Other TCP connections** and
     **External DNS lookups** (Direct network protocols, each is a
     toggle). The remaining protocol toggles are not needed for
     this setup.
   - **The ACL policy.** Save the receive-only policy described
     under Security below in the Tailscale admin console, and tell
     Muse it is saved. This comes before the login: the VM joins
     with the tag the policy defines. A tailnet that already has
     the policy (from an earlier VM) needs nothing here.
   - **Tailscale login approval.** Open the login link provided by
     Muse and approve the VM in a browser.
   - **Connection prompt approvals.** On first start, Tailscale
     contacts its relay servers worldwide to select the fastest one.
     Each new address generates an approval prompt. The set is
     finite; once approved, the prompts stop.
4. Once the core setup passes its checks, Muse asks whether you
   also want the optional OpenAI-compatible API bridge
   (INSTALL.md section 11) configured, and sets it up if you
   say yes.

After installation, the setup is self-maintaining: reboots and VM
replacements recover automatically.

## How it works

### Nix

A Muse VM preserves only the home directory between reboots; all
other filesystems are wiped. The Nix store therefore resides on a
disk image inside the home directory and is bind-mounted into place
on demand by a wrapper script. A single configuration setting
(`ignored-acls`) works around an immutable file marker that this
platform stamps on files, which stock Nix otherwise refuses to
process.

### Boot recovery

No usable systemd is available for custom services in this
environment. Instead, a runtime hook polls every 5 seconds for a
marker file that exists only after a successful boot setup. The
first poll that finds the marker missing runs a single Nix command,
which triggers the wrapper's self-healing steps. Recovery is
idempotent: every step checks whether its piece is already in
place before recreating it, so a partial failure is simply
retried on the next poll and repeated boots converge to the same
state.

The same poll is a watchdog between reboots: if the Tailscale
daemon or the API Bridge server is enabled and its process is gone,
the poll runs the recovery again, which restarts it. After three
failed recoveries in a row, Muse is woken once in the main chat to
run the health check and tell you what fails.

### Tailscale

The platform's built-in Tailscale is a minimal client that cannot
accept inbound connections. This setup installs the full upstream
`tailscaled` from Nix and runs it in userspace-networking mode,
because the VM's gateway passes no UDP and relay-over-HTTPS is the
available data path. Daemon state is stored in the home directory,
so the node remains registered across reboots without re-login.

## Repository layout

| File | Description |
|---|---|
| `README.md` | This document |
| `QUICKSTART.md` | Short step-by-step for the user: Tailscale policy, setup, checks, using the API Bridge |
| `SYSTEM_PROMPT.md` | Copy/paste prompt for delegating the installation to Muse |
| `INSTALL.md` | Step-by-step installation guide followed by Muse |
| `files/bin/nixwrap` | Wrapper invoked by every `nix`/`tailscale` command |
| `files/bin/xattr-retry.c` | Source of the xattr-retry preload shim (CI publishes the built .so as a release asset) |
| `files/nix/setup-nix.sh` | Full Nix install/reinstall script |
| `files/nix/ignored-acls.txt` | Single source for the `ignored-acls` list in nix.conf |
| `files/scripts/install-files.sh` | Phase B installer (records the install manifest; `--check` reports drift) |
| `files/scripts/doctor.sh` | Layer-by-layer health check (§9) |
| `files/hooks/nix-boot-trigger.sh` | Boot recovery and service watchdog poll script |
| `files/hooks/nix-boot-trigger.json` | Hook registration parameters |
| `files/scripts/bootstrap-tailscale.sh` | Idempotent `tailscaled` starter |
| `files/tailscale/policy.jsonc` | Tailscale ACL policy for the admin console |
| `files/api-bridge/` | Optional module: OpenAI-compatible bridge package (server, respond tool, derivation) |
| `files/scripts/bootstrap-api-bridge.sh` | Idempotent starter for the bridge server |
| `files/hooks/api-bridge.sh` | Poll script for the bridge job hook |

## Optional module: API Bridge

The repository also contains an optional module that exposes the
VM's Muse agent as an OpenAI-compatible HTTP endpoint on the
tailnet (`files/api-bridge/`, packaged with Nix), for users who
want to point their own programs or agents at Muse over
Tailscale. It is opt-in and independent of the base setup;
`INSTALL.md` §11 covers installation and operation.

An API key for the bridge is as powerful as chat access to the
VM's agent. Each request is a full agent turn: the agent follows
the instructions in the request and can use everything it can use
in chat, including running commands on the VM. Text that a client
program passes along from elsewhere (a web page, a document, an
email) reaches the agent as part of the request, so instructions
hidden in such text can be acted on. Keep the keys private, give
each device its own, and be deliberate about which programs you
point at the bridge. The receive-only policy below is what keeps
the agent, whatever it is told, from reaching your other devices.

## Security

The VM joins the tailnet as `tag:muse`, not under the account
owner's identity: you approve its login, and from then on the tag
is its identity and the policy below decides what it can do. The
Tailscale node key persists in `~/.local/state/tailscale/`; to
revoke the VM's access permanently, delete the node in the
Tailscale admin console or delete that state directory.

### Required: apply the receive-only ACL policy

The policy makes the VM a pure SSH target: `tag:muse` appears as
a source in no rule, so the VM can initiate nothing on the
tailnet, while the owner's devices retain normal access to it and
to everything else. Tailscale enforces this outside the VM, so
nothing running on the VM can lift it. The policy includes tests,
so a later edit that breaks either property causes Tailscale to
refuse the save.

The policy is saved before the VM joins, because the VM joins
with `--advertise-tags=tag:muse` and Tailscale refuses a tag the
policy does not define. A VM that joined without the tag would be
a normal tailnet member with the account owner's full access; the
setup never does that, and the health check (`doctor.sh`) fails a
node that does not carry the tag.

Several VMs use the same tag, each with its own hostname. The
policy is written once: it covers every `tag:muse` device, and
those devices cannot reach each other either.

To apply it, the user works in the Tailscale admin console,
under **Access Controls** (the policy editor). Which path to
take depends on the state of the existing policy. The
complete example policy is
[files/tailscale/policy.jsonc](files/tailscale/policy.jsonc).

**If the existing policy is the untouched Tailscale default**
(or contains nothing worth keeping), it can be replaced
wholesale with the contents of that file. Then replace
`your-own-login@example.com` in its `tests` section with your
own Tailscale login, and heed the warning about other tags
below before saving.

**If the existing policy has rules that matter, merge
instead.** Merging adds entries and changes one thing: an
accept rule whose source is `"*"`. Four steps, all taken from
the example file:

1. In `tagOwners`, add the entry
   `"tag:muse": ["autogroup:member"]`.
2. In `acls`, make sure no accept rule has `"*"` as a source.
   Tailscale's default policy consists of one such rule,
   `"src": ["*"]` to `"dst": ["*:*"]`, and `*` means every
   device, tagged ones included: with it in place a tagged VM
   can still reach everything on the tailnet. Change the `"*"`
   to `"autogroup:member"`, so the rule reads:

   ```jsonc
   {
       "action": "accept",
       "src":    ["autogroup:member"],
       "dst":    ["*:*"],
   },
   ```

   Your own devices keep the access they have. Other tagged
   devices do not; see the warning below.

   If the policy is more restrictive and no rule lets members
   reach the VM, append this narrower
   entry to the `acls` array instead, which grants members
   access to the VM and nothing else:

   ```jsonc
   {
       "action": "accept",
       "src":    ["autogroup:member"],
       "dst":    ["tag:muse:*"],
   },
   ```

   The property that must hold either way, and the whole
   mechanism of the policy: `tag:muse` appears as a source
   in no rule anywhere.
3. Append this entry to the `ssh` array:

   ```jsonc
   {
       "action": "accept",
       "src":    ["autogroup:member"],
       "dst":    ["tag:muse"],
       "users":  ["autogroup:nonroot", "root"],
   },
   ```

   The example file's second SSH rule (the `autogroup:self`
   check rule) is part of the default policy already; add it
   only if it is missing.
4. Append the two entries from the file's `tests` array to
   the policy's `tests` (creating the array if it has none),
   replacing `your-own-login@example.com` with your own
   Tailscale login. Do not leave the tests out: they are what
   proves the VM can reach nothing, and what stops a later
   edit from undoing it.

Either way, finish with:

5. Save. Tailscale evaluates the policy's `tests` on save
   and refuses to save if any check fails. A refusal that
   names `tag:muse` means some rule still lets it out,
   usually a `"*"` source left from step 2.
6. Tell Muse the policy is saved. Muse then joins the VM with
   `--advertise-tags=tag:muse`, and you approve its login
   link.

Warning, for both paths: if the tailnet has other tagged
devices, removing `"*"` as a source (by replacing the policy
or by step 2) leaves their tags as a source in no rule, and a
tag that appears as a source in no rule can initiate nothing,
so they are silently locked out unless their tags are added
to the `src` list of the allow-all rule, as the comments in
the file describe. Do not add `tag:muse` as a source.

## Requirements

- A Muse VM (the environment described under "The machine" in [INSTALL.md](INSTALL.md))
- A Tailscale account (the free tier is sufficient)
- A few minutes for the manual steps listed under Quick start
