# Locking it down

At this point the agents VM worked, but by default a new Tailscale device can reach every other device, and the VM was also sitting on my home network like any other computer. An agent could, in theory, reach my desktop or the Proxmox admin page either way. This chapter is about closing both paths:

- The **Tailscale policy** controls what devices can reach each other over Tailscale.
- The **Proxmox firewall** controls what the VM can reach on the regular home network.

## Tailscale tags and rules

The default Tailscale policy has one line that matters: everything can reach everything. The fix was to tag the VM. Tailscale lets you tag a device, like `tag:agents`, and a tagged device stops counting as "one of my devices." Then I changed the allow-everything rule (Tailscale calls these grants) to "my own devices can reach everything." The VM matches no rule, so it can't start a connection to anything on my Tailscale network. I can still connect to it, because replies are always allowed. Its normal internet access doesn't go through these rules, so that keeps working.

The policy also supports tests: things that must be allowed or must be blocked. Tailscale refuses to save the policy if a test fails, so I can't reopen a hole by accident later. I added tests saying the VM must not reach the Proxmox web page, SSH on pve1, or SSH on my desktop.

My first save failed. I'd uncommented the example `tagOwners` block but left it saying `tag:example` instead of `tag:agents`, so the tag I was testing didn't exist. The test caught it, which is the whole point of having tests. One word later it saved, I tagged the VM in the admin console, and the VM's attempt to reach the Proxmox page over Tailscale timed out.

Here's the shape of the policy as it ended up, with placeholder addresses. The last two grants and the second test were added in chapters 6 and 7.

```json
{
  "tagOwners": {
    "tag:agents":  ["autogroup:admin"],
    "tag:grokbot": ["autogroup:admin"],
  },
  "hosts": {
    "prometheus": "100.x.x.2",
    "agents":     "100.x.x.3",
  },
  "grants": [
    // My own devices can reach everything.
    {"src": ["autogroup:member"], "dst": ["*"], "ip": ["*"]},
    // The agents VM can only reach Ollama on the desktop.
    {"src": ["tag:agents"], "dst": ["prometheus"], "ip": ["tcp:11434"]},
    // Grok Bot can only reach T3 (HTTPS) on the agents VM.
    {"src": ["tag:grokbot"], "dst": ["agents"], "ip": ["tcp:443"]},
  ],
  "tests": [
    {
      "src":    "tag:agents",
      "deny":   ["<pve1>:8006", "<pve1>:22", "<prometheus>:22"],
      "accept": ["<prometheus>:11434"],
    },
    {
      "src":    "tag:grokbot",
      "accept": ["<agents>:443"],
      "deny":   ["<agents>:22", "<pve1>:8006", "<pve1>:22", "<prometheus>:22", "<prometheus>:11434"],
    },
  ],
}
```

(Tailscale's policy file allows comments and trailing commas. The real file also keeps the default Tailscale SSH section, which I'm not using.)

## The gap I didn't see

That Tailscale fence only covers Tailscale addresses. The VM is also plugged into my home network through Proxmox, so it could still reach pve1 and my desktop directly at their home addresses, without touching Tailscale. The test was one command on the VM:

```bash
curl -k -m 5 https://192.168.1.249:8006
```
This asks pve1's web interface for its login page and gives up after five seconds.

It came back with the page's HTML, so the path was open. I ran that test late at night and then rebooted my desktop into Windows without thinking, and then worried I'd broken something. I hadn't. The curl only read a login page, and the VM and T3 live on pve1, so they don't care what my desktop is running. The only thing I lose in Windows is my SSH key, which lives on the Linux side. I left the gap overnight (no agent runs unless I start one) and fixed it the next day.

## The Proxmox firewall

Proxmox has a firewall at three levels: Datacenter (the master switch), the host, and each VM. VM rules only work once the Datacenter switch is on, but turning that on also starts blocking incoming traffic to pve1 itself, including the web interface. So my own access rules had to go in first.

Before that, I took a VM snapshot called `pre-firewall` and made sure I knew the way back in: if I locked myself out, I could plug a keyboard and monitor into the ThinkCentre and run `pve-firewall stop`.

Then my mistake. I added my four access rules on the VM's firewall page instead of the Datacenter page. Both pages look almost the same, and the only giveaway is the header above the rules. In that spot, the rules would have controlled traffic into the VM and done nothing to keep me able to reach Proxmox. Nothing was turned on yet, so no harm done. I deleted them and added them again under Datacenter:

- Allow TCP port 8006 (web interface) and 22 (SSH) from my home network, `192.168.1.0/24`
- Allow the same two from Tailscale's address range, `100.64.0.0/10`
- Everything else coming in: dropped

I flipped the switch with my browser tab still open as a safety net, then tested three ways in: the web interface from a new tab at the home address, the web interface over Tailscale, and SSH over Tailscale. All three worked.

Then the VM's own rules. Proxmox adds each new rule at the top and checks rules top to bottom, using the first match, so order matters. The final list:

| # | Direction | Rule | Why |
| --- | --- | --- | --- |
| 1 | Out | Drop anything to IPv6 (`::/0`) | Added later, see the IPv6 section |
| 2 | Out | Allow to the router (`192.168.1.1`) | The VM gets its address, DNS, and internet through it |
| 3 | Out | Allow UDP from port 41641 to `192.168.1.0/24` | Lets Tailscale connect directly to my devices |
| 4 | Out | Drop anything else to `192.168.1.0/24` | The actual fence: no home network access |
| 5 | In | Allow UDP to port 41641 | The other half of Tailscale's direct connections |

I also turned on the DHCP option so the VM can still renew its address. Rule 3 needs a word: Tailscale tries to connect devices directly, and on the same home network it does that over UDP port 41641. Without that rule it would still work, but traffic between the VM and my desktop would detour through Tailscale's relay servers over Starlink. Only encrypted Tailscale traffic gets through, and the Tailscale policy still decides what's allowed inside it.

When I sent a screenshot of the rules, the destination column was cut off at `192.168.1.…`, so I widened it to confirm both said `192.168.1.0/24`. Without the `/24`, the rule would only cover a single address and the block would miss pve1 and my desktop.

Then the tests from the VM. The curl to pve1 timed out. A normal website still loaded. `tailscale ping prometheus` reported a direct connection over the home network, not a relay. And I could still SSH in from my desktop (it asked for my passphrase three times, probably a typo on my end).

## Closing IPv6 both ways

All of those rules use IPv4 addresses, and the Proxmox firewall applies them only to IPv4. Starlink hands out IPv6 too, so I checked:

```bash
ip -6 addr show ens18
```
This lists the IPv6 addresses on the VM's network card.

It had a full set, including a public one and a home-network one. That meant an agent might be able to reach my other machines over IPv6 and go straight around the firewall. The VM doesn't need IPv6 for anything, so I closed it two ways:

1. A firewall rule that drops all outgoing IPv6 (rule 1 above). It lives on pve1, so nothing inside the VM can undo it, even with root. I confirmed with `curl -6 -m 5 https://example.com`, which now timed out.
2. Turning IPv6 off on the VM's network card. Without this, programs keep trying IPv6 first and waiting for the firewall to drop it, which shows up as random slowness.

```bash
echo 'net.ipv6.conf.ens18.disable_ipv6 = 1' | sudo tee /etc/sysctl.d/90-no-ipv6-lan.conf
sudo sysctl --system
```
The first line writes a setting that turns IPv6 off on the VM's network card at every boot, and the second loads it now. It uses `sudo tee` because `sudo echo ... > file` doesn't work: the `>` part runs as my normal user, not root.

I rebooted to make sure it stuck. IPv6 stayed off, the internet still worked, and T3 came back on its own. (My first try at checking T3 was `systemectl`. The second was `systemctl`.)

## Snapshots

Once that all checked out, I took a third snapshot. Now there are:

- `clean-base`: fresh Debian, nothing installed
- `pre-firewall`: T3 working, before any firewall changes
- `firewall-done`: locked down and tested

If an experiment goes badly, I'm one click from a known good state.

## Keeping T3 alive

Coding agents can eat memory, and when Linux runs out it starts killing processes. If it kills the T3 server, or SSH or Tailscale, I lose my way in until I restart the VM from Proxmox. T3 has a command for this:

```bash
t3 service protect
```
This sets aside some memory for T3 and tells Linux to kill other processes, like a runaway agent, before it touches T3. It offered to protect Tailscale and SSH the same way, and I said yes to both.

It works by adding small override files to those services, the same idea as the SSH settings file in chapter 3, and `t3 service protect --undo` removes them. After `t3 service restart`, the status showed the new override in place.

I took `firewall-done` just before running this, which is fine. If I ever roll back to that snapshot, I just run protect again.
