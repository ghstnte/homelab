# What's next

The compute side is in good shape. Here's what's still on the list.

## The NAS

Storage gets its own box. The leading plan is a small 10-inch rack, a RackMate T0, with a mini-ITX NAS board built around a low-power Intel N100 or N305 chip, running TrueNAS Scale. Those boards usually have several SATA ports and an NVMe slot, so the four 2TB SATA SSDs become the storage pool and my spare 2TB NVMe can be the boot drive. This is where ZFS comes in, since protecting data is the NAS's whole job. With four drives I'll be choosing between RAIDZ1 (about 6TB usable, survives one drive failure) and two mirrored pairs (about 4TB usable, faster rebuilds). Either way, RAID isn't a backup, so important stuff still needs a second copy. I haven't bought the rack or the board yet.

## Services over Tailscale

Once storage exists, there's a long list of things I could self-host: SearXNG (a private search engine I already use), n8n for automations, a dashboard, uptime monitoring, my own git server, and photo or document storage later. The rule stays the same as everything else here: reachable over Tailscale only, nothing open to the internet. The Pi might end up running network-wide ad blocking.

## Smaller cleanup

- Fixed addresses or DHCP reservations for the switch and the VM, so nothing moves around.
- An SSH agent on my desktop so I'm not typing my key passphrase on every connection.
- A dotfiles repo for config files like the Ollama override, which has no secrets in it.

## VLANs

The GS305E supports VLANs, and I want to use them to split the lab off from the rest of the house. That's real CCNA practice on real hardware.

## Packet Tracer esports cafe

Separately, I'm designing the network for an esports cafe in Cisco Packet Tracer, with VLANs, as part of my CCNA studying. Packet Tracer lets me design things I can't afford to buy, and the lab lets me run into the problems that only show up on real gear.

## The Meter grant

Meter offers a grant of up to $2,000 for people getting into network engineering. I'm aiming at software and AI more than networking as a career, but networking is a real part of that path, especially for self-hosting. I didn't want to apply cold. I'd rather show finished work: this lab, a written network and VLAN plan, the cafe design, and a parts list where each item is tied to something I'd learn from it. This repo is the start of that.
