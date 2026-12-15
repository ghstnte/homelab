# The agents VM and T3 Code

## Why a separate VM

I use AI coding agents a lot. They're useful because they run commands, install packages, and edit files on their own. That's also the risk: a bad command, or a web page with hidden instructions in it, can make an agent do something I never asked for. I asked whether I really needed a sandboxed VM, and the answer convinced me:

- If an agent wrecks things, it wrecks its own VM, not Proxmox or anything else I run later.
- My desktop's SSH key and personal files are never inside it.
- Proxmox can snapshot the VM in seconds, so I can undo a bad run.
- I decide how much RAM and CPU it gets, so a runaway agent can't starve everything else.

A lighter container would use less RAM but shares the host's kernel, so it's a weaker fence. With 32GB in the box, a VM costs very little.

## Why T3 Code

My original plan was to run Hermes and Herdr, two agent tools, in that VM. Then I looked at T3 Code and liked it more. T3 doesn't write code itself. It's a control panel for coding agents like Claude Code and Codex. A server runs where the code lives, and the apps on my desktop and phone are just remote controls. The heavy model work happens in the cloud on my subscriptions, so the ThinkCentre doesn't need a GPU, and since it's always on, I can start a task at my desk and check on it from my phone. When I want a local model, the VM can use my desktop's GPU (chapter 6).

T3 doesn't sandbox anything by itself. Agents still run commands on whatever machine hosts the server, so it still belongs in a VM.

## Building the VM

Proxmox can download an installer image straight from a link, so I grabbed the small Debian "netinst" installer that way. Then I created VM 100, named `agents`, in the web interface:

- Modern defaults (q35 machine type, UEFI), with the QEMU guest agent option ticked
- 4 CPU cores, CPU type "host" so it gets the real processor features
- 12GB of RAM, allowed to shrink to 8GB if Proxmox needs memory back (that's called ballooning)
- A 100GB disk on `vmdata`
- Its network card on the normal home network, with the Proxmox firewall box left ticked for later

In the Debian installer I left the root password blank on purpose. That locks the root account and gives my normal user `sudo` instead, so every admin action is deliberate. For software, the plan was SSH server and standard utilities only, no desktop. I missed that screen and installed the full GNOME desktop by accident. Since the VM was brand new with nothing on it, I stopped it and reinstalled from scratch rather than trying to rip GNOME out afterward. That took ten minutes and left me with a truly clean base.

After the reinstall I set it up the same way as pve1: SSH key copied over, password logins turned off, everything updated, and the guest agent installed. The guest agent is a small helper that lets Proxmox see the VM's address, shut it down cleanly, and take consistent snapshots.

```bash
sudo apt install -y qemu-guest-agent
```
This installs the guest agent inside the VM.

There was a snag here that wasn't mine. Grok Bot read the VM's address off my screenshot as .140 when it was .148, and the commands it gave me failed with "No route to host." It started walking me through network troubleshooting until I asked if it had misread the number. It had. Small thing, but a good reminder to check the inputs before debugging the system.

Then I took my first snapshot, `clean-base`, with "Include RAM" unchecked. A snapshot saves the VM's state so you can jump back to it later, and a disk-only one just boots fresh from that point.

## Tailscale and the agents

The minimal Debian install didn't even have `curl`, so the Tailscale install command failed until I installed it (along with git, which the agents need anyway). Once the VM was on Tailscale, I could reach it as `agents` from my desktop.

Next came Claude Code. After installing it, the terminal said "command not found," because the installer put it in a folder my shell wasn't looking in yet. Adding that folder to my shell's search path fixed it.

The first time Claude Code started, it asked whether to trust the current folder, which was my home folder. I clicked yes before reading the advice to use a dedicated projects folder instead. The trust itself only lasted that session, so there was nothing to undo, and from then on agent work went in `~/projects`. But it left a leftover I didn't find until the end of the build (chapter 7).

## Getting T3 running

I installed T3 with its install script and set it up as a background service, so it starts with the VM and keeps running when I log out:

```bash
t3 service install
sudo loginctl enable-linger ghstnte
```
The first sets T3 up as a service under my user. The second ("linger") lets my user's services keep running when nobody is logged in.

Then pairing, which shares T3 on my private network:

```bash
t3 pair --tailscale
```
This publishes T3 with Tailscale Serve, which gives it an HTTPS address that only my Tailscale devices can reach, and prints a pairing link and QR code that expire after five minutes.

That didn't work on the first try, or the second. First, pairing failed because the T3 service wasn't actually running yet: on Linux it needs linger turned on before it can start, so I re-ran the install and checked with `t3 service status`. Then T3 found the server but Tailscale refused to publish it, because only root can change Tailscale settings by default. The fix was in the error message:

```bash
sudo tailscale set --operator=$USER
```
This lets my normal user manage Tailscale without sudo.

That one has a trade-off. My agents run as the same user, so they could change Tailscale settings too. The risky one is Funnel, a Tailscale feature that puts a service on the public internet. I checked my Tailscale policy, and it had no rule allowing Funnel at all, so even an operator can't turn it on.

I also turned on MagicDNS and HTTPS certificates in the Tailscale admin console, so T3 gets a real certificate instead of a browser warning. I skipped T3's `t3 up` and its hosted relay service on purpose, because I want the only way in to be my own private network.

To test the whole chain, I made a tiny git repo at `~/projects/hello`, added it as a project in T3, and from my phone asked an agent to write a hello world Python script and run it. The answer came back in a few seconds. Phone, Tailscale, T3, agent, VM: all working. The thread runs in "Full access" mode, meaning agents run commands without asking first. That's fine inside this VM, since the VM is the fence. I wouldn't do it on my desktop.

The fence wasn't finished, though. The VM could still reach the rest of my network.
