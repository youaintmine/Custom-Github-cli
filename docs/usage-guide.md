# Custom Git CLI Tools - Usage Guide

This guide covers how to use `ghp` (GitHub Profile Manager) and `git-start` (Git Repository Dashboard).

---

## Table of Contents

1. [Installation](#installation)
2. [ghp - GitHub Profile Manager](#ghp---github-profile-manager)
3. [git-start - Repository Dashboard](#git-start---repository-dashboard)

---

## Installation

### Prerequisites

- macOS with Zsh shell
- Git installed
- SSH keys configured for GitHub accounts

### Setup

1. **Ensure `~/.local/bin` exists:**
   ```bash
   mkdir -p ~/.local/bin
   ```

2. **Add to PATH** (add to `~/.zshrc`):
   ```bash
   export PATH="$HOME/.local/bin:$PATH"
   ```

3. **Reload shell:**
   ```bash
   source ~/.zshrc
   ```

4. **Copy scripts to `~/.local/bin/`:**
   ```bash
   cp ghp ~/.local/bin/
   cp git-start ~/.local/bin/
   chmod +x ~/.local/bin/ghp ~/.local/bin/git-start
   ```

---

## ghp - GitHub Profile Manager

Manage multiple GitHub accounts with different SSH keys.

### Configuration

Edit the `PROFILES` array in `ghp` to match your accounts:

```zsh
PROFILES=(
    "personal:github-personal:your-username:~/.ssh/your-key"
    "work:github-work:work-username:~/.ssh/work-key"
)
```

**Format:** `name:ssh_host:github_username:ssh_key_path`

You also need matching entries in `~/.ssh/config`:

```
Host github-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/your-key
    IdentitiesOnly yes

Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/work-key
    IdentitiesOnly yes
```

### Commands

#### `ghp list`
List all configured profiles with their details.

```bash
$ ghp list

GitHub Profile Manager

Available Profiles:

  personal
    Host:     github-personal
    Username: youaintmine
    Key:      ~/.ssh/youaintmine_tech

  work
    Host:     github-work
    Username: baarish-verona
    Key:      ~/.ssh/id_ed25519
```

#### `ghp clone`
Clone a repository using a specific profile.

```bash
$ ghp clone

Select a profile:

  1) personal (youaintmine)
  2) work (baarish-verona)

Enter choice [1-2]: 1

Enter repo (format: owner/repo): youaintmine/my-project

Cloning: git@github-personal:youaintmine/my-project.git
```

#### `ghp init`
Initialize current directory with a remote using a specific profile.

```bash
$ cd my-new-project
$ ghp init

# Select profile, enter repo path
# Optionally set local user.name and user.email
```

#### `ghp switch`
Switch an existing repo to use a different profile.

```bash
$ cd existing-repo
$ ghp switch

Current remote: git@github-work:org/repo.git

Select a profile:
  1) personal (youaintmine)
  2) work (baarish-verona)

Enter choice [1-2]: 1

Remote updated to: git@github-personal:org/repo.git
```

#### `ghp status`
Check which profile the current repo is using.

```bash
$ ghp status

Repository Status:

  Remote URL:  git@github-personal:youaintmine/repo.git
  Profile:     personal
  User Name:   Your Name
  User Email:  your@email.com
```

#### `ghp test`
Test SSH connections for all profiles.

```bash
$ ghp test

Testing SSH connections:

Testing personal (github-personal)...
  Connected as youaintmine

Testing work (github-work)...
  Connected as baarish-verona
```

#### `ghp help`
Show help message with all commands.

```bash
$ ghp help
```

---

## git-start - Repository Dashboard

Display a comprehensive dashboard of your Git repository.

### Usage

Run in any Git repository:

```bash
# Direct invocation
git-start

# As git subcommand
git start
```

### Sample Output

```
╭──────────────────────────────────────────────────────────────╮
│  📁 my-project
╰──────────────────────────────────────────────────────────────╯

Profile
  ⚙  personal (ghp)

Branch
  ⎇  main
  ✓ up to date with origin/main

Status
  ●  2 staged
  ●  1 modified
  ●  3 untracked

Stash
  ◊  1 stashed changes

Recent Commits
  a74bbc2  Add new feature (2 hours ago)
  b82cde3  Fix bug in login (5 hours ago)
  c93def4  Update dependencies (1 day ago)
  d04ef56  Refactor utils (2 days ago)
  e15fg67  Initial commit (3 days ago)


Remotes
  origin  git@github-personal:user/repo.git

Branches
  3 local, 5 remote

─────────────────────────────────────────────────────────────────
Quick: git status │ git log │ git diff │ git fetch
```

### Features

| Section | Description |
|---------|-------------|
| **Header** | Repository name with decorative border |
| **Profile** | Which ghp profile is being used (if detected) |
| **Branch** | Current branch with upstream tracking status |
| **Status** | Staged, modified, and untracked file counts |
| **Stash** | Number of stashed changes (if any) |
| **Recent Commits** | Last 5 commits with hash, message, and time |
| **Remotes** | All configured remote repositories |
| **Branches** | Count of local and remote branches |
| **Quick** | Helpful command hints |

### Indicators

| Symbol | Color | Meaning |
|--------|-------|---------|
| `✓` | Green | Clean/up-to-date |
| `●` | Green | Staged changes |
| `●` | Yellow | Modified files |
| `●` | Red | Untracked files |
| `◊` | Magenta | Stashed changes |
| `↑N` | Green | Commits ahead of upstream |
| `↓N` | Yellow | Commits behind upstream |
| `⎇` | Green | Branch indicator |
| `⚙` | Magenta | Profile indicator |

---

## Workflow Examples

### Starting a New Personal Project

```bash
# Create and enter directory
mkdir my-project && cd my-project
git init

# Set up with personal profile
ghp init
# Select "personal", enter "youaintmine/my-project"
# Set user.name and user.email when prompted

# Check dashboard
git-start

# Work on your project...
git add .
git commit -m "Initial commit"
git push -u origin main
```

### Cloning a Work Repository

```bash
# Clone with work profile
ghp clone
# Select "work", enter "company/project"

cd project

# Verify setup
git-start
ghp status
```

### Switching a Repo Between Profiles

```bash
cd some-repo

# Check current profile
ghp status

# Switch to different profile
ghp switch
# Select new profile

# Verify change
git-start
```

---

## Troubleshooting

### "command not found: git-start"

Ensure `~/.local/bin` is in your PATH:
```bash
echo $PATH | grep -q ".local/bin" && echo "OK" || echo "Not in PATH"
```

Add to `~/.zshrc` if missing:
```bash
export PATH="$HOME/.local/bin:$PATH"
```

### Profile not detected in git-start

The profile detection matches the SSH host in the remote URL. Ensure your remote uses the correct host:
```bash
git remote -v
# Should show: git@github-personal:... or git@github-work:...
```

If it shows `git@github.com:...`, use `ghp switch` to update it.

### SSH connection fails

Test your SSH configuration:
```bash
ghp test
```

Verify your `~/.ssh/config` has the correct host entries and key paths.
