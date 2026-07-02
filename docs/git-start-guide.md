# Building git-start from Scratch

A step-by-step guide to building a Git repository dashboard tool.

## Overview

`git-start` is a command-line tool that displays a comprehensive dashboard of your Git repository's status, including branch info, working tree status, recent commits, and more.

## Prerequisites

- macOS or Linux
- Zsh shell (default on macOS)
- Git installed and configured

## Step 1: Create the Script File

Create a new file in your PATH:

```bash
mkdir -p ~/.local/bin
touch ~/.local/bin/git-start
chmod +x ~/.local/bin/git-start
```

## Step 2: Add the Shebang and Colors

Start with the shell declaration and color definitions:

```zsh
#!/bin/zsh

# git-start - A Git repository dashboard

# Colors
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[0;33m'
BLUE='\033[0;34m'
MAGENTA='\033[0;35m'
CYAN='\033[0;36m'
BOLD='\033[1m'
DIM='\033[2m'
RESET='\033[0m'
```

### ANSI Color Codes Reference

| Variable | Code | Description |
|----------|------|-------------|
| `RED` | `\033[0;31m` | Error states, untracked files |
| `GREEN` | `\033[0;32m` | Success states, staged files |
| `YELLOW` | `\033[0;33m` | Warning states, modified files |
| `BLUE` | `\033[0;34m` | Section headers |
| `MAGENTA` | `\033[0;35m` | Special indicators |
| `CYAN` | `\033[0;36m` | Decorative elements |
| `BOLD` | `\033[1m` | Emphasis |
| `DIM` | `\033[2m` | Subdued text |
| `RESET` | `\033[0m` | Reset formatting |

## Step 3: Add Repository Check

Ensure the script only runs inside a Git repository:

```zsh
# Check if we're in a git repository
if ! git rev-parse --is-inside-work-tree &>/dev/null; then
    echo "${RED}Error: Not a git repository${RESET}"
    exit 1
fi
```

## Step 4: Gather Repository Information

Collect basic repository details:

```zsh
# Get repository info
REPO_ROOT=$(git rev-parse --show-toplevel)
REPO_NAME=$(basename "$REPO_ROOT")
CURRENT_BRANCH=$(git branch --show-current 2>/dev/null || echo "detached")
```

## Step 5: Create the Header

Display a styled header with the repository name:

```zsh
# Header
echo ""
echo "${BOLD}${CYAN}╭──────────────────────────────────────────────────────────────╮${RESET}"
echo "${BOLD}${CYAN}│${RESET}  ${BOLD}📁 ${REPO_NAME}${RESET}"
echo "${BOLD}${CYAN}╰──────────────────────────────────────────────────────────────╯${RESET}"
echo ""
```

## Step 6: Add Branch Information

Show current branch and upstream tracking status:

```zsh
# Current branch
echo "${BOLD}${BLUE}Branch${RESET}"
echo "  ${GREEN}⎇${RESET}  ${BOLD}${CURRENT_BRANCH}${RESET}"

# Upstream info
UPSTREAM=$(git rev-parse --abbrev-ref --symbolic-full-name @{u} 2>/dev/null)
if [[ -n "$UPSTREAM" ]]; then
    AHEAD=$(git rev-list --count @{u}..HEAD 2>/dev/null || echo "0")
    BEHIND=$(git rev-list --count HEAD..@{u} 2>/dev/null || echo "0")

    if [[ "$AHEAD" -gt 0 ]] && [[ "$BEHIND" -gt 0 ]]; then
        echo "  ${DIM}↑${AHEAD} ↓${BEHIND} vs ${UPSTREAM}${RESET}"
    elif [[ "$AHEAD" -gt 0 ]]; then
        echo "  ${GREEN}↑${AHEAD}${RESET} ${DIM}ahead of ${UPSTREAM}${RESET}"
    elif [[ "$BEHIND" -gt 0 ]]; then
        echo "  ${YELLOW}↓${BEHIND}${RESET} ${DIM}behind ${UPSTREAM}${RESET}"
    else
        echo "  ${DIM}✓ up to date with ${UPSTREAM}${RESET}"
    fi
fi
echo ""
```

## Step 7: Add Working Directory Status

Display staged, modified, and untracked file counts:

```zsh
# Working directory status
echo "${BOLD}${BLUE}Status${RESET}"
STAGED=$(git diff --cached --numstat 2>/dev/null | wc -l | tr -d ' ')
MODIFIED=$(git diff --numstat 2>/dev/null | wc -l | tr -d ' ')
UNTRACKED=$(git ls-files --others --exclude-standard 2>/dev/null | wc -l | tr -d ' ')

if [[ "$STAGED" -eq 0 ]] && [[ "$MODIFIED" -eq 0 ]] && [[ "$UNTRACKED" -eq 0 ]]; then
    echo "  ${GREEN}✓${RESET}  Working tree clean"
else
    [[ "$STAGED" -gt 0 ]] && echo "  ${GREEN}●${RESET}  ${STAGED} staged"
    [[ "$MODIFIED" -gt 0 ]] && echo "  ${YELLOW}●${RESET}  ${MODIFIED} modified"
    [[ "$UNTRACKED" -gt 0 ]] && echo "  ${RED}●${RESET}  ${UNTRACKED} untracked"
fi
echo ""
```

## Step 8: Add Stash Information

Show stash count if any exist:

```zsh
# Stash
STASH_COUNT=$(git stash list 2>/dev/null | wc -l | tr -d ' ')
if [[ "$STASH_COUNT" -gt 0 ]]; then
    echo "${BOLD}${BLUE}Stash${RESET}"
    echo "  ${MAGENTA}◊${RESET}  ${STASH_COUNT} stashed changes"
    echo ""
fi
```

## Step 9: Add Recent Commits

Display the last 5 commits:

```zsh
# Recent commits
echo "${BOLD}${BLUE}Recent Commits${RESET}"
git log --oneline -5 --format="  %C(dim)%h%C(reset)  %s %C(dim)(%cr)%C(reset)" --color=always 2>/dev/null
echo ""
echo ""
```

## Step 10: Add Remote Information

List all configured remotes:

```zsh
# Remotes
REMOTES=$(git remote 2>/dev/null)
if [[ -n "$REMOTES" ]]; then
    echo "${BOLD}${BLUE}Remotes${RESET}"
    echo "$REMOTES" | while IFS= read -r remote; do
        URL=$(git remote get-url "$remote" 2>/dev/null)
        echo "  ${CYAN}${remote}${RESET}  ${DIM}${URL}${RESET}"
    done
    echo ""
fi
```

## Step 11: Add Branch Summary

Show local and remote branch counts:

```zsh
# Branches summary
LOCAL_BRANCHES=$(git branch | wc -l | tr -d ' ')
REMOTE_BRANCHES=$(git branch -r 2>/dev/null | grep -v HEAD | wc -l | tr -d ' ')
echo "${BOLD}${BLUE}Branches${RESET}"
echo "  ${LOCAL_BRANCHES} local, ${REMOTE_BRANCHES} remote"
echo ""
```

## Step 12: Add Quick Actions Footer

Provide helpful command hints:

```zsh
# Quick actions hint
echo "${DIM}─────────────────────────────────────────────────────────────────${RESET}"
echo "${DIM}Quick: ${RESET}git status${DIM} │ ${RESET}git log${DIM} │ ${RESET}git diff${DIM} │ ${RESET}git fetch${RESET}"
echo ""
```

## Step 13: (Optional) Add ghp Profile Detection

If you use the `ghp` (GitHub Profile Manager) tool, add profile detection:

```zsh
# Profile definitions (same as ghp)
PROFILES=(
    "personal:github-personal:username1:~/.ssh/key1"
    "work:github-work:username2:~/.ssh/key2"
)

# Detect which ghp profile the repo uses
detect_profile() {
    local remote_url=$(git remote get-url origin 2>/dev/null)
    if [[ -z "$remote_url" ]]; then
        echo ""
        return
    fi

    for p in "${PROFILES[@]}"; do
        local name=$(echo "$p" | cut -d: -f1)
        local host=$(echo "$p" | cut -d: -f2)
        if [[ "$remote_url" == *"$host"* ]]; then
            echo "$name"
            return
        fi
    done
    echo ""
}
```

Then display it after the header:

```zsh
PROFILE=$(detect_profile)
if [[ -n "$PROFILE" ]]; then
    echo "${BOLD}${BLUE}Profile${RESET}"
    echo "  ${MAGENTA}⚙${RESET}  ${BOLD}${PROFILE}${RESET} ${DIM}(ghp)${RESET}"
    echo ""
fi
```

## Git Commands Reference

| Command | Purpose |
|---------|---------|
| `git rev-parse --is-inside-work-tree` | Check if in a git repo |
| `git rev-parse --show-toplevel` | Get repo root path |
| `git branch --show-current` | Get current branch name |
| `git rev-parse --abbrev-ref --symbolic-full-name @{u}` | Get upstream branch |
| `git rev-list --count @{u}..HEAD` | Count commits ahead |
| `git rev-list --count HEAD..@{u}` | Count commits behind |
| `git diff --cached --numstat` | Count staged files |
| `git diff --numstat` | Count modified files |
| `git ls-files --others --exclude-standard` | List untracked files |
| `git stash list` | List stashes |
| `git log --oneline -5` | Recent commits |
| `git remote` | List remotes |
| `git remote get-url <name>` | Get remote URL |
| `git branch` | List local branches |
| `git branch -r` | List remote branches |

## Installation

```bash
# Ensure ~/.local/bin exists and is in PATH
mkdir -p ~/.local/bin

# Add to PATH (add to ~/.zshrc)
export PATH="$HOME/.local/bin:$PATH"

# Make executable
chmod +x ~/.local/bin/git-start
```

## Testing

```bash
# Direct invocation
git-start

# As git subcommand
git start
```
