# homelab

This is the write-up of my homelab: a small used office PC running as a server, a cheap managed switch, and my gaming desktop, set up so I can run AI coding agents at home without giving them the keys to my whole network.

A bit about me: I'm a self-taught aspiring software and AI engineer. I work full time in a field that has nothing to do with computers, so most of this got built at night and on weekends. I'm learning programming fundamentals, studying networking for the CCNA, and trying to build real things instead of only reading about them. This lab is one of those things.

## What the lab is for

Right now its main job is running coding agents (Claude Code, managed through an open-source app called T3 Code) inside a locked-down virtual machine. I can start and check on agent work from my phone or laptop, and the agents can't wander onto the rest of my home network. When I want a local model instead of a cloud one, the VM can borrow the GPU in my desktop, through one port and nothing else.

Later it will also include a NAS for storage and a handful of self-hosted services, all reachable only over my private Tailscale network.

## How I built it

I planned and built this with Grok Bot, an AI assistant, helping me. It suggested options, explained what each step did and why, and checked my screenshots before I moved on. I did the hands-on part: opening up the hardware, clicking through the Proxmox web interface and the installers, working in the terminal, typing and pasting the commands, taking snapshots, and testing that each piece worked. Having every step explained is how I actually learned it instead of copying it. Neither of us was perfect, and the mistakes are in here too.

## Hardware

<img src="docs/images/desk-setup.jpg" alt="Netgear GS305E switch sitting on the ThinkCentre M920x Tiny, with the Raspberry Pi 5 to the left and loose cables in front" width="500">

*The lab as it sits today: the switch on top of the ThinkCentre, the Pi on the left. The cable management will get fixed once it all goes in a rack.*

| Device | What it is | Job |
| --- | --- | --- |
| pve1 | Lenovo ThinkCentre M920x Tiny, 32GB RAM, the 256GB NVMe it came with plus a 2TB NVMe I added | Proxmox server that hosts the agents VM |
| Switch | Netgear GS305E, 5-port gigabit, supports VLANs | Wired network for the lab |
| prometheus | My desktop: AMD RX 7900 XT (20GB), 64GB RAM, CachyOS Linux, can also boot Windows | Daily driver, and the GPU for local models |
| pi-lab | Raspberry Pi 5 | On the network, no job in this build yet |
| Spare drives | Four 2TB SATA SSDs and one more 2TB NVMe | Saved for the NAS |
| Internet | Starlink | Home connection |

## How it connects

```mermaid
flowchart LR
  internet((Starlink)) --- lan[Home network<br/>router + GS305E switch]
  lan --- pve1[pve1<br/>Proxmox]
  lan --- desk[prometheus<br/>desktop + GPU]
  lan --- pi[pi-lab<br/>Pi 5]
  pve1 --> vm[agents VM<br/>T3 Code + coding agents]
  phone[Phone / laptop] -. Tailscale .-> vm
  bot[Grok Bot] -. Tailscale, HTTPS only .-> vm
  vm -. Tailscale, Ollama port only .-> desk
```

Solid lines are the normal home network. Dotted lines go over Tailscale, a private encrypted network between my own devices. The agents VM is blocked from talking to anything on the home network except the router, so the dotted lines are the only ways in or out of it, and each one is limited to a single port.

## Chapters

1. [Hardware](docs/01-hardware.md): what I had, what I bought, and the switch that wouldn't show up
2. [Proxmox](docs/02-proxmox.md): picking the server OS and installing it
3. [Remote access and Tailscale](docs/03-remote-access-tailscale.md): SSH keys and the private network
4. [The agents VM and T3 Code](docs/04-agents-vm-and-t3.md): a sandbox for coding agents
5. [Locking it down](docs/05-locking-it-down.md): Tailscale rules, the Proxmox firewall, IPv6, snapshots, and keeping T3 alive
6. [Local LLM with Ollama](docs/06-local-llm-ollama.md): sharing the desktop GPU with the VM
7. [Connecting Grok Bot](docs/07-connecting-grok-bot.md): letting my assistant drive the agents
8. [What's next](docs/08-whats-next.md): NAS, services, VLANs, and the networking projects

Plus [lessons learned](docs/lessons-learned.md), the short version of what I'd tell someone starting out.

A note on privacy: this repo is public, so my Tailscale addresses, tailnet name, and anything secret are replaced with placeholders. The home network addresses (192.168.1.x) are the normal private kind every home router hands out, so I left a few in where they make the steps easier to follow.

## License

The writing in this repo is shared under [CC BY 4.0](LICENSE). Feel free to reuse it, just give credit.
