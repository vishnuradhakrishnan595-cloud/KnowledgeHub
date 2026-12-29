# SSH Authentication with GitHub

## 1. Definition

SSH stands for Secure Shell.

SSH is a secure network protocol used to authenticate and communicate with remote systems.

GitHub supports SSH authentication so developers can connect their local Git repositories to GitHub without repeatedly entering their GitHub credentials.

## 2. Why Do We Need SSH?

Suppose you are working on a project and frequently push code to GitHub.

SSH allows your computer to authenticate using an SSH key pair.

This is more convenient than repeatedly entering credentials.

## 3. SSH Key Pair

An SSH key pair contains two keys:

### Public Key

The public key can be shared with GitHub.

### Private Key

The private key stays on your computer and must never be shared.

GitHub uses the public key to recognize your computer.

## 4. Generate SSH Keys

Open Windows CMD or Git Bash.

Check whether SSH keys already exist:

```bash
dir %USERPROFILE%\.ssh
```

If you already have a suitable SSH key, you may reuse it.

Otherwise, generate an Ed25519 key:

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

Follow the prompts.

You can use a passphrase to protect the private key.

## 5. Start SSH Agent

In Git Bash:

```bash
eval "$(ssh-agent -s)"
```

Add your key:

```bash
ssh-add ~/.ssh/id_ed25519
```

For Windows OpenSSH in PowerShell, the SSH agent service can instead be started using the Windows service management commands.

## 6. Copy the Public Key

In Git Bash:

```bash
clip < ~/.ssh/id_ed25519.pub
```

In Windows CMD:

```cmd
clip < "%USERPROFILE%\.ssh\id_ed25519.pub"
```

Copy only the `.pub` public key.

Never copy or upload the private key.

## 7. Add SSH Key to GitHub

1. Sign in to GitHub.
2. Open Settings.
3. Select SSH and GPG keys.
4. Select New SSH key.
5. Enter a descriptive title.
6. Paste your public key.
7. Save the key.

## 8. Test SSH Connection

Execute:

```bash
ssh -T git@github.com
```

On first connection, verify GitHub's host-key fingerprint against its official published fingerprints.

A successful authentication message identifies your GitHub account.

## 9. SSH vs HTTPS

| SSH | HTTPS |
|---|---|
| Uses SSH key authentication | Uses HTTPS and credential authentication |
| Remote URL begins with `git@github.com:` | Remote URL begins with `https://github.com/` |
| Convenient after key setup | Convenient with Git Credential Manager |
| Requires SSH key configuration | Usually simpler to start with |

## 10. Real-World Use Case

You are developing a project on your laptop.

You want to push updates to GitHub regularly.

After configuring SSH, you can use an SSH remote URL and authenticate with your registered key.

## 11. Security Best Practices

- Never share private SSH keys.
- Use a passphrase.
- Do not commit SSH keys to GitHub.
- Remove compromised keys from GitHub.
- Verify SSH host fingerprints.
- Use separate keys when your security requirements demand them.

## 12. Practice Exercises

1. Check your existing SSH directory.
2. Generate an Ed25519 SSH key if needed.
3. Identify the public and private key files.
4. Add your public key to GitHub.
5. Test SSH authentication.
6. Create an SSH-based remote repository connection.

## 13. Interview Questions

**Q1. What is SSH?**

A secure protocol used for remote communication and authentication.

**Q2. What is an SSH key pair?**

A public key and a private key used together for authentication.

**Q3. Which key should be uploaded to GitHub?**

The public key.

**Q4. Should you share your private key?**

Never.

**Q5. What is the difference between SSH and HTTPS?**

They are different authentication and transport methods used to connect to remote repositories.

## 14. Summary

SSH authentication provides a secure way to connect your local Git environment to GitHub using a public/private key pair.