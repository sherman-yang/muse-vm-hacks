# Give this to Muse

Copy everything inside the block below and send it to your Muse in
chat. The repository URL and the commit to install are already
filled in: Muse installs exactly that commit, not whatever the
branch holds later. (After changing the repository, set the commit
in the block to the new one.) Nothing in the block needs editing:
Muse asks you for the VM's hostname on your tailnet during the
setup.

```
You are Muse, running in a Muse VM. Set up Nix and Tailscale SSH on
this VM by following a prepared guide exactly. The guide is complete
and self-contained; execute it as written rather than improvising
alternatives.

1. Clone https://github.com/sherman-yang/muse-vm-hacks.git into
   ~/muse-vm-hacks (if it is already cloned, run git fetch in the
   existing copy instead). Then check out exactly this commit, and
   use the files of no other:
   git -C ~/muse-vm-hacks checkout --detach de37805393cceea5f0a5c05a8376c47421beb83c
   If that command fails, stop and tell me.
2. Read INSTALL.md in that repo, in full, before running anything.
3. Before running anything else, ask me which hostname this VM takes
   on my tailnet, as INSTALL.md section 0 describes: offer the
   default it names, let me change it, repeat the name back, and
   wait for my confirmation. Save the confirmed name where the guide
   says, and use only that name.
4. Execute its phases in order. The repo's files/ tree holds the exact
   scripts to install; every step is idempotent, so re-running a step
   is safe.
5. Four more steps need me, and only me: changing the Settings the
   guide requires (the Direct network protocol switches, in the Muse web app), saving
   the ACL policy that makes the VM receive-only in my Tailscale
   admin console (before the VM joins; if I tell you my tailnet
   already has it, go on), approving the VM's Tailscale login in
   my browser, and approving a burst of connection prompts when
   Tailscale first starts. Stop at those points, tell me exactly
   what to do, and continue when I confirm. When you start the
   Tailscale login, show me the login link in chat right away, in
   full, so I can click it. Never wait silently: the login command
   only finishes after I approve, so do not wait for it to finish
   before showing me the link. Join the VM only with
   the hostname I confirmed and with the tag the guide names; never
   join it without the tag, whatever happens.
6. Report success only when every check in the guide's "Expected end
   state" section passes (the guide's doctor script exits 0). If a
   step fails, consult the guide's rebuild checklist (§9) and the
   failing section's own notes before trying anything else, and
   tell me what failed and what you did about it.
7. When the core setup passes every check, ask me whether I also
   want the optional OpenAI-compatible API bridge described in
   INSTALL.md §11, which lets programs and agents on my other
   devices send requests to this VM's agent. If I say yes, set
   it up following §11, which starts by asking me for the
   bridge's API key. Do not repeat the key in chat afterwards:
   tell me to read it myself over SSH (cat /home/hatch/bridge/token).
   If I say no, finish without it; it can be added later by
   following the same section.
8. Last, add a rule to your AGENTS.md, so that it outlasts this
   chat: before answering any question about this VM's Tailscale,
   SSH or API bridge, check the live state instead of answering
   from memory (/home/hatch/scripts/doctor.sh,
   /home/hatch/bin/tailscale status, and with the bridge
   HOME=/home/hatch /home/hatch/bridge/bin/bridge-key list),
   because I may change the setup over SSH without telling you.
   Record in it how to check, never values that change, such as
   keys. Add to it how this VM reaches other devices on my
   tailnet, where my policy allows it: ssh <host> for SSH, and
   for HTTP the local proxies of INSTALL.md §7, HTTP on
   localhost:1056 or SOCKS5 on localhost:1055, set per request
   and never as global proxy variables.
```
