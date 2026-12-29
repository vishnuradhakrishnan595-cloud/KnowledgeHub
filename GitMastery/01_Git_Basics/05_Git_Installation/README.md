# Git Installation

## 1. Definition

Git installation is the process of installing the Git command-line tool on your computer so that you can manage repositories and track changes.

Git is available for Windows, Linux and macOS.

## 2. Why Do We Need Git?

Before using Git commands, you need Git installed on your operating system.

Git provides the commands needed to:
- Initialize repositories.
- Track changes.
- Create commits.
- Manage branches.
- Connect to remote repositories.

## 3. Install Git on Windows

### Step 1: Open the Official Website

https://git-scm.com/downloads/win

### Step 2: Download Git

Download the installer appropriate for your Windows system.

### Step 3: Run the Installer

Follow the setup wizard.

For beginners, the default installation options are generally suitable.

Ensure Git is available from the command line.

### Step 4: Finish Installation

Complete the installation wizard.

### Step 5: Verify Installation

Open CMD or VS Code terminal.

Execute:

`git --version`

Expected output will look similar to:

`git version 2.x.x.windows.x`

Your installed version may differ.

## 4. Install Git on Linux

For Ubuntu or Debian:

`sudo apt update`

`sudo apt install git`

Verify:

`git --version`

Other Linux distributions use their respective package managers.

## 5. Install Git on macOS

Install Git using the official installer or Homebrew.

Using Homebrew:

`brew install git`

Verify:

`git --version`

## 6. Git Installation Components

During Windows installation, you may encounter:

- Git Bash: Provides a Bash terminal with Git.
- Git GUI: A graphical interface for Git operations.
- Git Credential Manager: Helps manage Git authentication.
- Windows Explorer integration: Adds Git-related context menu options.

## 7. CMD vs Git Bash vs PowerShell

| Terminal | Description |
|---|---|
| CMD | Traditional Windows command-line interface |
| PowerShell | Advanced Windows shell |
| Git Bash | Bash environment for Git on Windows |
| VS Code Terminal | Integrated terminal supporting different shells |

Most standard Git commands work in all these terminals.

## 8. Common Installation Problems

### Problem 1: 'git' is not recognized

Possible cause:

Git is not installed or its executable directory is missing from PATH.

Solution:

Reinstall Git or configure the correct PATH, then restart the terminal.

### Problem 2: Old Git Version

Solution:

Update Git using the official installation source.

### Problem 3: Authentication Errors

Solution:

Check your remote URL and configure GitHub authentication using SSH or Git Credential Manager.

## 9. Practice Exercises

1. Install Git on your computer.
2. Check the installed Git version.
3. Open Git Bash.
4. Open the VS Code terminal.
5. Run `git --version` in both terminals.

## 10. Interview Questions

**Q1. How do you check the Git version?**

Use `git --version`.

**Q2. Is Git available on Windows?**

Yes. Git provides an official Windows installer.

**Q3. What is Git Bash?**

Git Bash provides a Bash terminal environment with Git commands on Windows.

**Q4. Can we use Git inside VS Code?**

Yes. VS Code provides an integrated terminal and graphical source-control interface.

## 11. Summary

Git must be installed before using its commands. After installation, verify it through the terminal and configure your user identity before making your first commit.