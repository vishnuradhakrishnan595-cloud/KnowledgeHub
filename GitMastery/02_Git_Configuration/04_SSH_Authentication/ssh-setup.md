# SSH Setup on Windows

## Step 1: Check Existing Keys

```cmd
dir "%USERPROFILE%\.ssh"
```

## Step 2: Generate a Key

```cmd
ssh-keygen -t ed25519 -C "your-email@example.com"
```

## Step 3: Copy the Public Key

```cmd
clip < "%USERPROFILE%\.ssh\id_ed25519.pub"
```

## Step 4: Add the Public Key to GitHub

GitHub → Settings → SSH and GPG keys → New SSH key.

## Step 5: Verify Connection

```cmd
ssh -T git@github.com
```

## Important Files

| File | Purpose |
|---|---|
| id_ed25519 | Private key |
| id_ed25519.pub | Public key |
| known_hosts | Saved SSH host identities |
| config | Optional SSH client configuration |

Never upload your private key.