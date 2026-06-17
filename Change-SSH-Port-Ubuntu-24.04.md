# Change SSH Port from 22 to 2233 on Ubuntu 24.04 (AWS EC2)

> **Before you start:** Keep your current SSH session open throughout this entire process. Do not close it until you've successfully logged in on the new port from a separate terminal. If something goes wrong, this session is your only way back in.

---

## Step 1: Add the New Port in the AWS Security Group

Go to: **AWS Console → EC2 → Security Groups → Inbound Rules**

Add a rule:

| Type | Protocol | Port |
|------|----------|------|
| Custom TCP | TCP | 2233 |

Save the rule. (Leave the existing port 22 rule in place for now — you'll remove it later, after the new port is confirmed working.)

---

## Step 2: Check UFW Status

```bash
sudo ufw status
```

**If UFW is active**, allow the new port:

```bash
sudo ufw allow 2233/tcp
sudo ufw status
```

**If UFW is inactive**, no action is needed here.

---

## Step 3: Back Up and Update SSH Configuration

Back up the config first:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```

Open the config:

```bash
sudo nano /etc/ssh/sshd_config
```

Find:

```
#Port 22
```

Change to:

```
Port 2233
```

Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X` in nano).

---

## Step 4: Validate SSH Configuration

Check for syntax errors:

```bash
sudo sshd -t
```

Verify the active configuration:

```bash
sudo sshd -T | grep port
```

Expected output:

```
port 2233
```

---

## Step 5: Restart SSH

```bash
sudo systemctl restart ssh
sudo systemctl status ssh
```

---

## Step 6: Test the New SSH Port

From a **new** local terminal (don't close your existing session):

```bash
ssh -i cloud.pem -p 2233 ubuntu@PUBLIC_IP
```

- If login works → skip ahead to **Step 10**.
- If you get `Connection refused` → continue to Step 7.

---

## Step 7: Check What Port SSH Is Listening On

```bash
sudo ss -tlnp | grep sshd
```

If the output shows:

```
0.0.0.0:22
```

SSH is still listening on port 22 despite the config change.

---

## Step 8: Check the SSH Socket Configuration

```bash
sudo systemctl cat ssh.socket
```

You may see:

```
ListenStream=0.0.0.0:22
ListenStream=[::]:22
```

**This is the cause.** Ubuntu 24.04 ships OpenSSH with systemd socket activation enabled by default, so `ssh.socket` controls the listening port and overrides whatever is set in `sshd_config`.

---

## Step 9: Configure an SSH Socket Override

Create an override:

```bash
sudo systemctl edit ssh.socket
```

Add the following inside the editor:

```ini
[Socket]
ListenStream=
ListenStream=0.0.0.0:2233
ListenStream=[::]:2233
```

> The blank `ListenStream=` line is required — it clears the inherited port 22 entries before the new ones are added.

Save and exit, then reload and restart:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
sudo systemctl restart ssh
```

---

## Step 10: Verify SSH Is Listening on Port 2233

```bash
sudo ss -tlnp | grep sshd
```

Expected:

```
LISTEN 0 4096 0.0.0.0:2233
LISTEN 0 4096 [::]:2233
```

---

## Step 11: Test SSH Access Again

```bash
ssh -i cloud.pem -p 2233 ubuntu@PUBLIC_IP
```

Confirm the login succeeds. **Keep your original SSH session open until this test passes.**

---

## Step 12: Remove Port 22 Access

Only do this after Step 11 succeeds.

**AWS Security Group:**
Remove the inbound rule for TCP port 22.

**UFW (if active):**

```bash
sudo ufw delete allow 22/tcp
sudo ufw status
```

---

## Verification Commands (Quick Reference)

```bash
sudo sshd -T | grep port            # Config check
sudo systemctl status ssh           # Service status
sudo systemctl status ssh.socket    # Socket status
sudo ss -tlnp | grep sshd           # Listening port
sudo ufw status                     # Firewall rules
```

---

## Result

SSH access is now available on port **2233** instead of port 22 on Ubuntu 24.04 (AWS EC2).

## Rollback (if needed)

If you get locked out before completing Step 12, use the AWS EC2 Serial Console or attach the volume to a rescue instance to restore the backup:

```bash
sudo cp /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
sudo systemctl restart ssh
```
