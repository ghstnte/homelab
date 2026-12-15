# Lessons learned

Snapshot before anything risky. It took a few seconds each time and made every scary step less scary.

Know your way back in before you lock the door. Before turning on the firewall I knew I could run `pve-firewall stop` from the ThinkCentre's own keyboard and screen. I never needed it, but I wouldn't have turned the firewall on without it.

Test what should fail, not only what should work. Seeing `Permission denied (publickey)` on purpose, or watching the VM fail to reach pve1, told me more than any "it works" did.

Check which level you're on. I put firewall rules on the VM when they belonged at the Datacenter level. Same-looking page, very different effect.

Read what you paste, and read the whole message before acting. A leftover `tag:example` would have protected nothing, and I saved one policy before doing the check I'd been asked to do.

Check the inputs before debugging the system. A misread .148 turned into a "No route to host" rabbit hole until I asked about the number.

A fence has more than one side. I had Tailscale locked down while the VM could still walk to my other machines over the home network, and I had IPv4 closed while IPv6 was wide open.

Don't open a service to the whole network just because a guide says to. Tailscale Serve plus one rule let exactly one machine use Ollama.

Look at the numbers. `ollama ps` showing 84% GPU is how I found out the model didn't fit, and two settings fixed it.

Give tools the least access that still works. Grok Bot gets one port on one VM through a connector I can revoke, not a shell.

Using an AI assistant didn't mean letting it do the thinking. It got things wrong sometimes too. I kept asking why until I could explain each step back, and that's the part that stuck.
