# Remote access and Tailscale

## SSH keys instead of passwords

SSH is how you get a terminal on another machine. By default you can log in with a password, which means anyone who can reach the server can keep guessing. A key pair is better: a private key that stays on my desktop, and a public key that goes on the server. The server only lets in whoever holds the private key.

My first try at copying a key to the server failed, because I didn't have a key yet. So I made one:

```bash
ssh-keygen -t ed25519 -C "ghstnte@prometheus"
```
This creates a key pair on the desktop. The label after `-C` just says which machine it came from.

I set a passphrase on it, which encrypts the private key so a copied key file alone is useless. The command also printed a little ASCII picture, called randomart, which is a drawing of the key's fingerprint so people can spot differences by shape. I thought that was cool enough to stop and ask about it.

```bash
ssh-copy-id root@192.168.1.249
```
This copies the public key onto pve1. It asks for the root password one last time.

After that, `ssh root@192.168.1.249` asked for my key's passphrase instead of the server password. That confused me for a minute, since it looked like I was still typing a password. The difference is that the passphrase unlocks the key on my own desktop and never goes to the server.

Then I turned password logins off. On the server:

```bash
echo "PasswordAuthentication no" > /etc/ssh/sshd_config.d/10-no-passwords.conf
sshd -t && systemctl reload ssh
```
The first line drops a small settings file that tells the SSH server to refuse passwords. The second checks the config for mistakes and only reloads SSH if the check passes.

I kept that session open and tested from a new terminal on my desktop. One more thing I had to get straight: the password test has to come from my desktop, not from inside the server session, because it's checking what an outsider can do.

```bash
ssh -o PubkeyAuthentication=no root@192.168.1.249
```
This tries to log in without offering the key, so the only thing left is a password.

It said `Permission denied (publickey)`, which is exactly what I wanted: passwords are refused, only keys get in.

## Tailscale

Tailscale builds a private network between your own devices, wherever they are. Each device gets its own address on it, traffic between them is encrypted, and nothing has to be opened on the router. That's nice with Starlink, and it means none of my services sit on the public internet.

My Mac was already on my Tailscale network. On pve1 I ran Tailscale's install script and then `tailscale up`, which prints a link to approve the device. My desktop runs CachyOS, so there I installed it from the package manager instead:

```bash
sudo pacman -S tailscale
sudo systemctl enable --now tailscaled
sudo tailscale up
```
These install Tailscale, start its background service now and at every boot, and log the desktop into my account.

For pve1 I turned off key expiry in the Tailscale admin console. Normally devices have to log in again every few months, which is fine for a laptop but annoying for a server that's supposed to stay up.

Now the Proxmox web interface and SSH work from anywhere over Tailscale, and with MagicDNS I can use the name `pve1` instead of an address. With the base server done, it was time for the part I built all this for.
