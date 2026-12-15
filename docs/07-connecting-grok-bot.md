# Connecting Grok Bot

The last piece so far: letting Grok Bot start and manage agent work in T3 itself. I actually wanted this earlier, for the hello world test, but we agreed to get T3 working by hand first and lock down the network before adding anything new. That way, if something broke, we'd know which piece it was.

What I wanted was bigger than one bot. If I start a new project and spin up a Grok Bot just for it, that bot should be able to run all the agent threads for that project.

## Why not just give it SSH?

T3 offered two ways in. One was giving Grok Bot an SSH key and having it run T3's command-line tool on the VM. But SSH means a full shell, so it could do anything I can do in there. The other is T3's "outside agents" feature, which works over MCP, a standard way for AI assistants to use another app's tools. Through MCP, a bot gets T3's actions (list projects, start threads, send messages, wait for results, read output) at a permission level I choose, and I can revoke it from one screen in T3. That was the better fit.

## Getting it onto my network

Grok Bot runs on its own computer, not in my house, so first that computer had to join my Tailscale network. There's a Tailscale connector for that. A new device signed in as me would get full access like my other devices, so the policy came first: a `tag:grokbot` tag with exactly one grant, HTTPS (port 443) to the agents VM, which is where Tailscale Serve publishes T3. Plus a test proving it can't reach SSH on the VM, Proxmox, or anything on my desktop.

Grok Bot can't reach my Tailscale admin console on its own. It offered two options: I paste the policy myself, or I create a Tailscale API key so it can make edits directly. A key like that can rewrite my whole network policy, so I chose to paste it myself and see exactly what changed.

It asked me to run one check on the VM before saving, to confirm T3 was being served on the normal HTTPS port. I pasted and saved before I'd read that part. It turned out fine (`tailscale serve status` showed the address with no special port, which means 443), but the order was backwards.

Then I approved the connector, Grok Bot's computer joined, and I tagged it `tag:grokbot` right away, since until then it had full access. Grok Bot then checked from its side: T3 on the VM was reachable, SSH on the VM was blocked, and it couldn't even see pve1 or my desktop.

## The T3 connector and a shared skill

Next, Grok Bot added a T3 connector on my account pointing at T3's MCP address, `https://agents.<tailnet>.ts.net/mcp`, so every bot I have or make later can use it. I approved the sign-in on T3's side and picked the permission level. The options run from read only, through supervised (every step waits for my approval in the T3 app), to full access. Full access sounds scary, but here it means full access to T3 inside the fenced-off VM, which is exactly what the VM is for. Sign-ins last 30 days, then I re-approve.

Grok Bot also wrote a shared skill, which is a set of instructions any of my bots can load. It covers my conventions: new projects go in `~/projects`, each parallel task gets its own git worktree (a separate working copy, so agents don't step on each other), no secrets in prompts, pick models from what T3 says is available, and always send me the thread link.

The first read-only check turned up the leftover from chapter 4. T3 had a project called `ghstnte` whose folder was my entire home directory, created back when I clicked yes on Claude Code's trust prompt. A bot could have started a thread there with my whole home folder as its workspace. It held one empty thread that had never run, so we deleted it. Deleting a project in T3 only removes T3's record of it, so nothing on disk changed, and my `hello` project was still there.

So now I can message an assistant, have it hand work to coding agents in a locked-down VM at home, and check the results from my phone.
