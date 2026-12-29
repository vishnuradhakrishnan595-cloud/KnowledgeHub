# SSH Troubleshooting

## Problem 1: Permission Denied (publickey)

Possible causes:
- Public key was not added to GitHub.
- Wrong private key is being used.
- SSH agent does not have the key loaded.

Check:

```bash
ssh-add -l
```

Test:

```bash
ssh -T git@github.com
```

## Problem 2: SSH Agent Is Not Running

In Git Bash:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

## Problem 3: Repository Uses HTTPS Instead of SSH

Check:

```bash
git remote -v
```

Change the remote:

```bash
git remote set-url origin git@github.com:USERNAME/REPOSITORY.git
```

## Problem 4: Host Key Verification Failed

Verify GitHub's published SSH host-key fingerprints.

Do not blindly accept an unknown or changed host key.

## Problem 5: Private Key Not Found

Check:

```cmd
dir "%USERPROFILE%\.ssh"
```

Ensure the key file exists and configure the correct SSH identity if you have multiple keys.

## Security Reminder

Never share:
- Private SSH keys.
- Personal access tokens.
- GitHub passwords.