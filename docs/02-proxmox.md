# Proxmox

The ThinkCentre runs Proxmox VE. Proxmox is a free operating system for running virtual machines. A virtual machine (VM) is a whole computer simulated in software, with its own operating system, that you can create, snapshot, and throw away.

## Why Proxmox

The day the switch arrived, I asked for my OS options ranked instead of just taking the first suggestion. Here's what we went through, given what I care about: isolation, learning, and running agents.

- **Plain Ubuntu Server or Debian with Docker.** The simplest setup, and I'd learn regular Linux server work deeply. The downside is weaker isolation: Docker containers all share the host's kernel (the core of the operating system), and there's no easy way to snapshot the whole machine. Also, inside Proxmox I can still run a Debian VM with Docker, so I don't lose this option.
- **Incus on Debian.** A lighter, command-line-first take on what Proxmox does. Good for learning, but the community is smaller and there are fewer tutorials, which matters when you're new.
- **TrueNAS Scale.** Built for storage, with apps on the side. That makes more sense on a NAS than on a box with room for one or two drives. I still plan to use it, on the NAS.
- **Unraid.** Friendly, with a big app store, but it's paid and storage-focused, so it doesn't play to what the ThinkCentre is good at.

Proxmox gave me real VMs, snapshots I can roll back to, a built-in firewall, and a web interface where I can see everything. The cost is one more layer to learn.

ZFS came up too. It's a filesystem that checks your data for silent corruption and can repair it. It mostly pays off with several drives, so I left it for the NAS.

## Installing it

Before installing, I went into the BIOS (F1 at power-on) and turned on Intel Virtualization Technology and VT-d, which VMs need. I also set it to power back on after an outage, so the server comes back by itself.

Then I booted the Proxmox installer from a USB stick. The important choices:

- **Target disk:** the 256GB drive, double-checked so I didn't wipe the 2TB one.
- **Hostname:** `pve1.lab`.
- **A fixed address:** `192.168.1.249`. A server needs an address that doesn't change, or you can't find it. I picked one near the top of the range so it stays out of the block the router hands out automatically. (Before this, the ThinkCentre was just picking up a random address from the router.)

After that, everything else happens from my desktop's browser at `https://192.168.1.249:8006`. The browser warns about the certificate the first time, which is normal because Proxmox makes its own.

## First steps after install

Proxmox shows a "no valid subscription" popup at every login. It's free software, and the subscription only pays for their enterprise update channel and support, so I click OK and move on. But it does mean the default update source won't work without a license. So in the web interface I went to Updates, then Repositories, disabled the enterprise entries, and added the free "No-Subscription" one. Then I refreshed and upgraded from the same screen and rebooted. That left me on Proxmox VE 9.3.1, fully up to date.

Last, I turned the 2TB drive into storage for VMs, from Disks, then LVM-Thin, then Create: Thinpool. I named it `vmdata`. "Thin" means a VM's disk only takes up the space it actually uses, not the full size I give it, and it supports snapshots.

By then it was almost 3 AM, so I stopped there. The server worked, and I could log in from the browser. The next thing was fixing how I log in from the terminal.
