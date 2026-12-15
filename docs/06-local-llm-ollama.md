# Local LLM with Ollama

Cloud models do most of the work, but I wanted the option of running a model at home on my desktop's RX 7900 XT. It has 20GB of video memory, which is enough for a good mid-size model. Ollama is the program that runs it, and it was already installed on my desktop.

## Sharing it without exposing it

Ollama only listens on the desktop itself by default (`127.0.0.1`, which means "this machine only"). Ollama has no password, so anyone who can reach its port can use it. The common advice online is to make it listen on every network interface, which would put it on my whole home network, including in front of the agents VM I just fenced off.

So I left Ollama alone and used Tailscale Serve to pass that one port through to my private network:

```bash
sudo tailscale serve --bg --tcp 11434 tcp://localhost:11434
```
This makes port 11434 on the desktop's Tailscale address forward to Ollama, and keeps it running in the background.

Ollama already had an override file I'd set up earlier, so we checked it didn't change where Ollama listens. It only set the context length. `ss -tlnp | grep 11434` confirmed it: Ollama on `127.0.0.1`, Tailscale Serve on the Tailscale interface, and nothing on the home network address.

Then the policy. Tagged devices don't count as "my devices," so the VM had no access to anything on Tailscale. I added one grant letting `tag:agents` reach the desktop on port 11434 and nothing else, plus an `accept` line in the existing test so every save checks that Ollama is reachable and SSH still isn't (the policy is in chapter 5). Grok Bot also pointed out that a comment I'd kept above the new grant still said the VM couldn't reach anything, which was no longer true.

From the VM:

```bash
curl http://prometheus:11434
```
This should print "Ollama is running".

It did, and `/api/tags` listed my models. The VM can use the GPU, and it still can't SSH into my desktop.

## Which model

I have the regular `qwen3.5:27b` plus a couple of "abliterated" versions, which have their refusal training stripped out. For chatting that's fine, but for agents that can run commands, I'm sticking with the regular one. Refusals are one more brake on an agent doing something destructive.

## The model didn't fit, then it did

My override sets the context length to 65,536 tokens. Context is how much text the model can keep in mind at once, and agents use a lot of it. I sent a test prompt from the VM and checked on the desktop:

```bash
ollama ps
```
This shows loaded models, how much memory they use, and how much is on the GPU versus the CPU.

It said 21GB, split 16% CPU and 84% GPU. About 3GB had spilled into regular system memory, which makes every token slower. The model itself is about 17.5GB. The rest is the KV cache, the model's working memory for the conversation, and it grows with the context length.

The fix was to store that cache at lower precision. I opened the override with `sudo systemctl edit ollama` and added two lines under the context setting:

```ini
Environment="OLLAMA_FLASH_ATTENTION=1"
Environment="OLLAMA_KV_CACHE_TYPE=q8_0"
```
Flash attention is a more memory-efficient way to do the model's math, and it's required for `q8_0`, which stores the KV cache at 8-bit instead of 16-bit and roughly halves its size with almost no quality difference.

After `sudo systemctl restart ollama`, it showed 18GB at 100% GPU, with the full context. If it ever spills again, the next step is dropping the context to 32,768.

One more confusing moment: the test request from the VM seemed to hang, and an earlier one had printed long lists of numbers. Qwen thinks before it answers, and with streaming off the request waits silently for the whole reply. The numbers were the conversation encoded as tokens, which is normal.
