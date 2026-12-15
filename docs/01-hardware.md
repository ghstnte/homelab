# Hardware

I didn't start by buying a rack full of gear. I started with what was already in the house.

That was a Lenovo ThinkCentre M920x Tiny with 32GB of RAM, a business desktop about the size of a hardcover book. It came with a 256GB NVMe drive. I also had a pile of storage: four 2TB SATA SSDs and two 2TB NVMe SSDs. Then there's my desktop, prometheus, with an AMD RX 7900 XT (20GB of video memory) and 64GB of RAM, plus a Raspberry Pi 5. Internet comes from Starlink.

## Opening up the Tiny

The M920x has two NVMe slots on the underside, so I added one of my 2TB drives. Lenovo has official videos for removing the covers and installing an M.2 drive on this exact model. When I got the bottom cover off, there were purple pads in the empty slot and I wasn't sure if I was supposed to pull them out. They're thermal pads that pull heat off the drive into the case, so they stay. The drive sits on top of them.

The plan from the start: the small 256GB drive runs the operating system, and the 2TB drive holds the virtual machines. Keeping them apart means I can rebuild one without touching the other.

## Why not make the ThinkCentre the NAS?

I had four SATA SSDs and wanted to put them to use, so it was the obvious question. But the Tiny only has room for one 2.5 inch drive. Using all four would have meant a USB enclosure hanging off the side, and that's a fragile way to store anything you care about. So the ThinkCentre became the compute server, and the SATA SSDs are saved for a separate NAS (chapter 8).

## The switch

For a while I was going to wait on a grant from Meter (more on that in chapter 8) before buying networking gear. Eventually I realized I was just holding myself back, so I bought a Netgear GS305E. It's a 5-port gigabit switch, and I picked it over a plain unmanaged one because it supports VLANs. A VLAN lets one physical switch act like several separate networks, which is exactly what I'm studying for the CCNA. I'm not using VLANs yet, but I wanted the option.

Getting it on the network was the first real troubleshooting of the build. The Starlink app could see a wired Netgear device but showed no address for it. So I checked from my desktop: `ip -4 addr` to see what network I was on, then a scan of the whole network with nmap (which I had to install first) to look for the switch's hardware address.

```bash
sudo nmap -sn 192.168.1.0/24
```
This pings every address on the home network and lists each device that answers, along with its hardware (MAC) address.

The switch wasn't there. It had never gotten an address from the router and had fallen back to its default address on a different network, `192.168.0.239`, printed on the sticker. To reach it, I temporarily gave my desktop a second address on that same network:

```bash
sudo ip addr add 192.168.0.10/24 dev enp10s0
```
This adds a temporary extra address to the desktop's network card so it can talk to a device sitting on the 192.168.0.x network.

That got me into the switch's web page. DHCP (the router handing out addresses automatically) was already turned on there, so my best guess is the switch booted before the router was ready and gave up asking. Ticking the refresh box made it ask again, and it moved onto my home network. Then I removed the temporary address.

I also asked whether the switch would slow down my games. It won't. Every port does a gigabit, which is well above what Starlink delivers, and the delay it adds is tiny next to Starlink's normal ping.
