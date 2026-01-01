# Claude AI Assistant Guide for dotfiles Repository

This document provides comprehensive guidance for AI assistants (Claude) working with this dotfiles repository. It covers the codebase structure, development workflows, conventions, and important context needed to make effective changes.

## Table of Contents

- [Repository Overview](#repository-overview)
- [Directory Structure](#directory-structure)
- [Git Workflow](#git-workflow)
- [Dotfile Management with rcm](#dotfile-management-with-rcm)
- [Shell Configuration](#shell-configuration)
- [Editor Configurations](#editor-configurations)
- [Package Management](#package-management)
- [Development Tools](#development-tools)
- [Key Conventions](#key-conventions)
- [Common Tasks](#common-tasks)

---

## Repository Overview

**Owner**: Alex Burgel (GitHub: @aburgel)
**Purpose**: Personal dotfiles repository for macOS development environments
**License**: MIT (2017)
**Dotfile Manager**: rcm (thoughtbot's dotfile manager)

This repository manages shell configurations (zsh), editor setups (Vim, VS Code), version control (git), terminal multiplexing (tmux), and system packages (Homebrew). It emphasizes modularity, extensibility through local overrides, and modern development tooling.

---

## Directory Structure

```
/home/user/dotfiles/
├── aliases                    # Shell aliases
├── Brewfile                   # Homebrew package definitions (53 lines)
├── gitconfig                  # Git configuration with 1Password signing
├── rcrc                       # rcm configuration (defines deployment rules)
├── rspec                      # RSpec test framework configuration
├── tmux.conf                  # tmux terminal multiplexer config
├── vimrc                      # Vim editor configuration (184 lines)
├── vimrc.bundles              # Vim plugin definitions via vim-plug (56 lines)
├── vscode.settings.json       # VS Code settings (93 lines)
├── zprofile                   # Zsh - Homebrew initialization
├── zshenv                     # Zsh - PATH validation
├── zshrc                      # Zsh - Main configuration loader (52 lines)
├── zsh_plugins.txt            # Antidote plugin manifest
├── claude/
│   └── CLAUDE.md             # This file - AI assistant documentation
├── hooks/
│   └── post-up               # rcm post-installation hook (vim, VS Code setup)
├── script/
│   └── setup                 # Initial setup automation (23 lines)
└── zsh/
    ├── configs/              # Modular zsh configurations
    │   ├── antidote          # Plugin manager initialization
    │   ├── asdf              # Version manager (Ruby, Node, Python, etc.)
    │   ├── assume            # AWS assume role alias
    │   ├── cargo             # Rust cargo environment
    │   ├── go                # Go language environment
    │   ├── poetry            # Python poetry PATH
    │   └── zsh_you_should_use # Plugin configuration
    └── functions/            # Custom shell functions
        └── postgres          # PostgreSQL helper (pg_kill_connections)
```

**Excluded from version control** (`.gitignore`):
- `.DS_Store`
- `private/` - Private/sensitive configurations
- `/ssh` - SSH keys
- `/Brewfile.lock.json`

---

## Git Workflow

### CRITICAL: Use Graphite CLI for All Git Interactions

This repository uses **Graphite** for managing stacked diffs and git operations.

**Core Commands:**
- **Create new branch and commit**: `gt create -m 'commit message'` (when on main)
- **Amend current commit**: `gt modify` (when on a feature branch)
- **Create new stack in series**: `gt create` (when already on a branch)

**Important Rules:**
1. **NEVER commit directly to main branch** - Always create a branch first
2. **NEVER modify main branch** - Use `gt create` to start new work
3. **Use `gt modify`** instead of `git commit --amend` to update commits
4. **Graphite manages the stack** - Don't use raw git commands for branch/commit operations

### Git Configuration Details

**Identity & Signing** (gitconfig:1-4):
- Name: Alex Burgel
- Email: aburgel@gmail.com
- GitHub: aburgel
- **Commit signing**: SSH via 1Password (`op-ssh-sign`)

**Workflow Settings**:
- Default branch: `main`
- Push default: `--force-with-lease` (safe force push)
- Pull: Fast-forward only (`ff = only`)
- Merge: Fast-forward only, rerere enabled
- Rebase: Autosquash enabled
- Fetch: Auto-prune deleted remote branches

**Key Aliases** (gitconfig:19-60):
```
aa        = add --all
ap        = add --patch
branches  = for-each-ref (formatted list with dates/authors)
ci        = commit -v
co        = checkout
pf        = push --force-with-lease
st        = status
```

**Tools**:
- Diff/Merge: Kaleidoscope
- Credentials: GitHub CLI (`gh auth git-credential`)
- LFS: Enabled

---

## Dotfile Management with rcm

### What is rcm?

rcm is thoughtbot's dotfile manager that symlinks files from this repository to your home directory.

### Configuration (rcrc)

```bash
EXCLUDES="README.md LICENSE script Brewfile Brewfile.lock.json"
DOTFILES_DIRS="$HOME/src/dotfiles"
UNDOTTED="bin"
```

**How it works:**
- Files in `/home/user/dotfiles/` are symlinked to `~/` with a dot prefix
- Example: `gitconfig` → `~/.gitconfig`
- `UNDOTTED="bin"` means `bin/` directory won't get a dot prefix
- Excluded files are NOT symlinked (docs, scripts, Brewfile)

### Commands

- **Initial setup**: `script/setup` (installs Homebrew, packages, and runs rcup)
- **Update dotfiles**: `rcup` (re-syncs all symlinks)
- **After rcup**: `hooks/post-up` runs automatically to:
  - Create `~/.psqlrc.local`
  - Install/update vim-plug
  - Run Vim PlugUpdate and PlugClean
  - Symlink VS Code settings to `~/Library/Application Support/Code/User/settings.json`

### Important: Local Override Pattern

Many configs support `.local` versions for machine-specific settings:
- `~/.vimrc.local` - Personal Vim overrides
- `~/.zshrc.local` - Personal Zsh overrides
- `~/.aliases.local` - Additional aliases
- `~/.psqlrc.local` - PostgreSQL client config

**These `.local` files are NOT tracked in git** - they're for personal customization.

---

## Shell Configuration

### Zsh Architecture

**Initialization order:**
1. **zprofile** - Initializes Homebrew environment (`eval "$(/opt/homebrew/bin/brew shellenv)"`)
2. **zshenv** - Validates PATH (warns if `.zshenv.local` modifies PATH incorrectly)
3. **zshrc** - Main configuration loader

### Zsh Loading Sequence (zshrc:1-52)

The main `zshrc` file loads configurations in this order:

```zsh
1. Custom functions from ~/.zsh/functions/*
2. Pre-configs from ~/.zsh/configs/pre/**/*
3. Main configs from ~/.zsh/configs/**/*
4. Post-configs from ~/.zsh/configs/post/**/*
5. Aliases from ~/.aliases
6. Sets EDITOR=/usr/bin/vim
7. Adds ~/bin to PATH
8. Initializes direnv (environment per directory)
9. Sources fzf if available (fuzzy finder)
```

### Modular Configurations (zsh/configs/)

Each file in `zsh/configs/` handles a specific tool or environment:

- **antidote** - Loads plugin manager and `zsh_plugins.txt`
- **asdf** - Multi-language version manager (Ruby, Node, Python, Elixir, etc.)
- **assume** - AWS assume role helper (sourced alias: `. assume`)
- **cargo** - Rust toolchain environment
- **go** - Go environment and GOPATH
- **poetry** - Python poetry PATH (`~/.local/bin`)
- **zsh_you_should_use** - Configures alias reminder plugin

### Zsh Plugins (zsh_plugins.txt)

Uses **Antidote** plugin manager (modern, faster than Oh-My-Zsh alone):

```
b4b4r07/emoji-cli                          # Emoji autocomplete in terminal
MichaelAquilina/zsh-you-should-use        # Reminds you to use aliases
ohmyzsh/ohmyzsh                            # Core Oh-My-Zsh framework
ohmyzsh/ohmyzsh path:plugins/autojump     # Quick directory jumping (j command)
ohmyzsh/ohmyzsh path:plugins/common-aliases
ohmyzsh/ohmyzsh path:plugins/git          # Git aliases (ga, gco, gst, etc.)
ohmyzsh/ohmyzsh path:plugins/poetry       # Python poetry completion
```

### Custom Functions (zsh/functions/)

**postgres** - PostgreSQL utilities:
```zsh
pg_kill_connections() {
  # Terminates all connections to a PostgreSQL database
  # Usage: pg_kill_connections database_name
}
```

### Aliases (aliases)

**Basic Unix shortcuts:**
```zsh
ll      = ls -al              # Long listing
ln      = ln -v               # Verbose symlinks
mkdir   = mkdir -p            # Create parent directories
e       = $EDITOR             # Quick editor
v       = $VISUAL             # Visual editor
ls      = ls -G               # Colorized ls
path    = echo $PATH | tr ":" "\n"  # Pretty-print PATH
```

**Additional aliases from Oh-My-Zsh git plugin:**
- `ga` = `git add`
- `gco` = `git checkout`
- `gst` = `git status`
- Many more - see Oh-My-Zsh git plugin documentation

---

## Editor Configurations

### Vim (vimrc + vimrc.bundles)

**Core Settings (vimrc:1-184):**
- Leader key: **Space**
- UTF-8 encoding, no swap files
- 2-space soft tabs, expand tabs to spaces
- Line numbers enabled, 80-character guide
- Incremental search, case-smart searching
- Syntax highlighting, dark background
- Vim-style navigation for splits and tmux integration

**Key Mappings:**
- `<C-p>` - FZF fuzzy file finder
- `<Leader>t` - Run test for current file (vim-test)
- `<Leader>s` - Run test nearest to cursor
- `<Leader>l` - Run last test
- `<Leader>a` - Run entire test suite
- `<Leader><Leader>` - Switch to previous file
- `]r` / `[r` - Navigate to next/previous ALE linting error
- **Arrow keys disabled** - Forces hjkl navigation for better habits

**Plugins (vimrc.bundles via vim-plug):**

*File Navigation:*
- **FZF** - Fuzzy file finder (uses ag/silver searcher preferentially)

*Code Quality:*
- **ALE** - Asynchronous linting engine

*Language Support:*
- vim-elixir (Elixir)
- vim-go (Go)
- vim-javascript (JavaScript)
- vim-ruby, vim-rails (Ruby/Rails)

*Git Integration:*
- vim-fugitive - Git commands in Vim
- vim-rhubarb - GitHub integration

*Testing & Productivity:*
- vim-test - Run tests from Vim
- vim-surround - Manipulate surrounding characters
- vim-projectionist - Project-specific configuration
- tComment - Fast commenting

**Auto-detection (vimrc:174-184):**
- Markdown files (`.md`)
- Config files (`aliases.local`, `zshrc.local` treated as shell scripts)
- Jumps to last cursor position when reopening files

### VS Code (vscode.settings.json)

**Editor Setup (vscode.settings.json:1-93):**
- **Font**: FiraCode with ligatures enabled
- **Cursor**: Block style, non-blinking
- **Format on save**: Enabled
- **Final newline**: Auto-inserted
- **Trailing whitespace**: Trimmed on save

**Language-Specific Formatters:**

*Python:*
- Formatter: **Ruff** (modern, fast linter/formatter)
- Organize imports on save
- Poetry virtualenvs: `~/Library/Caches/pypoetry/virtualenvs`
- Auto-import completions enabled

*Ruby:*
- Formatter: **Rubocop**
- LSP configured with asdf version manager
- Rails support

*TypeScript/JavaScript:*
- Formatter: **Prettier**
- Single quotes, trailing commas
- Tab width: 2 spaces

*JSON:*
- Formatter: Prettier

**Git Integration:**
- GitLens enabled with document-level code lens
- Shows git blame and authorship

**Search Exclusions:**
- `node_modules/`, `vendor/`, `bower_components/`

**Symlink Setup:**
Settings are symlinked to `~/Library/Application Support/Code/User/settings.json` via `hooks/post-up`

---

## Package Management

### Homebrew (Brewfile)

The Brewfile (53 lines) defines all system packages and applications.

**Taps (Additional sources):**
```ruby
tap "common-fate/granted"        # AWS access management
tap "homebrew/cask-fonts"        # Font installations
tap "thoughtbot/formulae"        # thoughtbot tools (rcm, etc.)
tap "withgraphite/tap"           # Graphite stacked diffs
```

**CLI Tools (26 formulae):**

*Shell Enhancement:*
- antidote, zsh, autojump, fzf, direnv

*Modern Unix Replacements:*
- **bat** (replaces cat with syntax highlighting)
- **dust** (replaces du with better visualization)
- **fd** (replaces find, faster and easier)

*Development Tools:*
- asdf (version manager)
- gh (GitHub CLI)
- hub (GitHub wrapper)
- graphite (stacked diffs)
- rcm (dotfile manager)

*AWS:*
- awscli
- granted (AWS SSO management)

*Data & Utilities:*
- jq (JSON processor)
- csvq (CSV query tool)
- pgcli (PostgreSQL CLI)
- wget, tldr, hexedit, mas (Mac App Store CLI)

**Applications (12 casks):**

*AI & Development:*
- claude, cursor
- warp (modern terminal)

*Productivity:*
- cleanshot (screenshots)
- dropbox
- linear-linear (issue tracking)
- tower (git GUI client)

*Browsers & Utilities:*
- firefox
- cloudflare-warp
- hey, kaleidoscope (diff tool)

*Fonts:*
- font-fira-code
- font-fira-mono-for-powerline

**Mac App Store Apps (9 via mas):**
- 1Password for Safari
- Bear (notes)
- Fantastical (calendar)
- Kagi for Safari
- Magnet (window management)
- Soulver 3 (calculations)
- Tailscale (VPN)
- Things 3 (tasks)
- Yoink (drag & drop shelf)

**Installation:**
```bash
brew bundle                    # Install all packages from Brewfile
brew bundle cleanup --force    # Remove packages not in Brewfile
```

---

## Development Tools

### Version Managers

**asdf** (zsh/configs/asdf):
- Multi-language version manager
- Manages: Ruby, Node.js, Python, Elixir, and more
- Integrated with VS Code Ruby LSP
- `.tool-versions` file defines project versions

### Language Environments

**Go** (zsh/configs/go):
- GOPATH configured
- `$GOPATH/bin` added to PATH
- Go workspace organization

**Rust** (zsh/configs/cargo):
- Cargo environment sourced from `~/.cargo/env`
- Rust toolchain managed by rustup

**Python** (zsh/configs/poetry):
- Poetry for dependency management
- `~/.local/bin` added to PATH
- Ruff for linting/formatting (VS Code)

**Ruby**:
- Managed via asdf
- vim-rails plugin for Vim
- Ruby LSP for VS Code
- Rubocop for formatting

### AWS Tools

**awscli** - AWS command line interface
**granted** - AWS SSO and profile management (Common Fate)
**assume** - Alias for assuming AWS roles (`. assume`)

Usage pattern:
```bash
granted sso login         # Authenticate with AWS SSO
. assume role-name        # Assume an IAM role
```

### Database Tools

**pgcli** - Enhanced PostgreSQL CLI with autocomplete
**pg_kill_connections** - Custom function to terminate DB connections

### Git Workflow Tools

**Primary**: Graphite CLI (`gt`) - Stacked diff workflow
**Secondary**: GitHub CLI (`gh`) - PR and issue management
**Legacy**: hub - GitHub wrapper for git

**Preference order**: Graphite > gh > hub

---

## Key Conventions

### 1. Local Override Pattern

**Pattern**: Load base config, then source `.local` version if it exists

Files supporting `.local` overrides:
- `~/.vimrc.local`
- `~/.zshrc.local`
- `~/.aliases.local`
- `~/.psqlrc.local`
- `~/.gitconfig.local`

**Important**: Never commit `.local` files - they're for machine-specific customization.

### 2. Modular Configuration

**Zsh**: Split into `zsh/configs/` by tool/purpose
**Loading order**: `pre/*` → main `**/*` → `post/*`
**Functions**: Separated into `zsh/functions/`

**Benefit**: Easy to add/remove tool configurations without editing main files.

### 3. Tool Preference Hierarchy

When multiple tools serve the same purpose, prefer:

- **Git workflow**: Graphite CLI > gh > hub > raw git
- **File search**: fd > find
- **Cat**: bat > cat
- **Disk usage**: dust > du
- **Shell**: Homebrew zsh > system zsh
- **JSON processing**: jq

### 4. PATH Management

**Order matters** (highest priority first):
1. `~/bin` - Personal scripts
2. `~/.local/bin` - Python poetry
3. `$GOPATH/bin` - Go binaries
4. Cargo binaries (managed by Rust)
5. Homebrew binaries
6. System binaries

**Homebrew initialization**: Must happen in `zprofile` before other configs.

### 5. Editor Integration

**Vim**:
- Auto-detects dotfile types (sets filetype for `*.local` files)
- FZF integrated for file finding
- vim-test for running tests

**VS Code**:
- Settings symlinked via `hooks/post-up`
- Format on save with language-specific formatters
- LSP integration for Ruby, Python, TypeScript

### 6. Testing Conventions

**Vim shortcuts**:
- `<Leader>t` - Test file
- `<Leader>s` - Test nearest
- `<Leader>l` - Last test
- `<Leader>a` - All tests

**RSpec**: Configuration in `rspec` file with colorized output.

### 7. Plugin Management

**Zsh**: Antidote (modern, static loading, faster than Oh-My-Zsh alone)
**Vim**: vim-plug (auto-update via `hooks/post-up`)
**VS Code**: Extensions managed manually

---

## Common Tasks

### Adding a New Zsh Configuration

**When**: Adding support for a new tool or environment.

**Steps**:
1. Create file: `zsh/configs/toolname`
2. Add initialization code
3. Run `rcup` to apply changes
4. Restart shell or `source ~/.zshrc`

**Example** (adding Node.js config):
```bash
# zsh/configs/nodejs
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

### Adding a Homebrew Package

**Steps**:
1. Edit `Brewfile`
2. Add line: `brew "package-name"` or `cask "app-name"`
3. Run: `brew bundle` to install
4. Commit: `gt create -m "Add package-name to Brewfile"`

### Adding a Vim Plugin

**Steps**:
1. Edit `vimrc.bundles`
2. Add: `Plug 'author/plugin-name'`
3. Run: `rcup` (triggers vim-plug update via hooks/post-up)
4. Or manually: `:PlugInstall` in Vim

### Adding a Zsh Plugin

**Steps**:
1. Edit `zsh_plugins.txt`
2. Add plugin line (see Antidote syntax)
3. Restart shell
4. Plugin loads automatically

### Updating All Tools

**Full system update**:
```bash
brew update && brew upgrade       # Update Homebrew packages
brew bundle cleanup --force       # Remove unlisted packages
rcup                              # Update dotfile symlinks
asdf plugin update --all          # Update asdf plugins
asdf update                       # Update asdf itself
```

### Adding a Custom Shell Function

**Steps**:
1. Create file: `zsh/functions/function_name`
2. Write function code
3. Run `rcup`
4. Function auto-loads when called

**Example**:
```bash
# zsh/functions/mkcd
mkcd() {
  mkdir -p "$1" && cd "$1"
}
```

### Creating Machine-Specific Config

**When**: Need settings that shouldn't be in version control.

**Steps**:
1. Create `.local` version: `~/.zshrc.local`, `~/.aliases.local`, etc.
2. Add machine-specific settings
3. **Do NOT commit** - `.local` files are gitignored

**Example** (`~/.aliases.local`):
```bash
# Work-specific aliases
alias vpn="sudo openconnect work-vpn.example.com"
```

### Working with Graphite

**Start new feature**:
```bash
gt create -m "Add new feature"    # Creates branch + commit
```

**Update current commit**:
```bash
# Make changes
gt modify                         # Amends current commit
```

**Create stacked changes**:
```bash
gt create -m "Add part 2"         # Creates new commit on top
```

**Submit for review**:
```bash
gt submit                         # Creates/updates PRs
```

### Troubleshooting

**Zsh not loading configs**:
```bash
echo $SHELL                       # Should be Homebrew zsh
which zsh                         # Should be /opt/homebrew/bin/zsh
source ~/.zshrc                   # Reload config
```

**Vim plugins not working**:
```bash
vim +PlugInstall +qall           # Install plugins
vim +PlugUpdate +qall            # Update plugins
```

**VS Code settings not applying**:
```bash
rcup                             # Re-run to trigger post-up hook
ls -la ~/Library/Application\ Support/Code/User/settings.json  # Check symlink
```

**PATH issues**:
```bash
path                             # Pretty-print PATH
echo $PATH                       # Raw PATH
# Check ~/.zshenv.local - may be incorrectly modifying PATH
```

---

## Important Context for AI Assistants

### When Making Changes

1. **Always use Graphite CLI** for git operations (not raw git commands)
2. **Never commit to main** - Use `gt create` to start new branches
3. **Prefer editing existing files** over creating new ones
4. **Follow the modular pattern** - Add configs to `zsh/configs/`, not main files
5. **Respect the local override pattern** - Don't commit `.local` files
6. **Update Brewfile** when adding tools, not install scripts
7. **Use rcup** after making changes to apply them
8. **Test changes** before committing (source configs, check for errors)

### File Modification Guidelines

**Safe to edit directly**:
- `Brewfile` - Add packages
- `aliases` - Add global aliases
- `zsh_plugins.txt` - Add plugins
- `vimrc.bundles` - Add Vim plugins
- `zsh/configs/*` - Add new tool configs
- `zsh/functions/*` - Add custom functions

**Edit carefully** (core configs):
- `zshrc` - Only modify if changing loading logic
- `vimrc` - Core editor behavior
- `gitconfig` - Personal identity and signing
- `rcrc` - Dotfile deployment rules

**Never edit**:
- `.git/*` - Git internals
- `.local` files - User-specific, not in repo
- `Brewfile.lock.json` - Auto-generated

### Configuration Change Workflow

1. **Identify the right file** (modular > monolithic)
2. **Read the file first** (understand existing patterns)
3. **Make minimal changes** (don't refactor unnecessarily)
4. **Test the change** (`rcup`, source files, verify)
5. **Commit with Graphite** (`gt create -m "descriptive message"`)
6. **Document if non-obvious** (add comments for complex logic)

### Understanding Dependencies

**Installation order matters**:
1. Homebrew (installed first by `script/setup`)
2. Homebrew packages (via `brew bundle`)
3. Dotfile symlinks (via `rcup`)
4. Post-up hook (Vim plugins, VS Code symlink)
5. Shell restart (load new configs)

**Runtime dependencies**:
- **Zsh plugins** require Antidote
- **Vim plugins** require vim-plug
- **asdf** requires language plugins installed separately
- **VS Code settings** require symlink from post-up hook

### Code Signing

**Important**: Commits are signed with SSH via 1Password.

**Configuration** (gitconfig:2-4):
```
signingkey = ssh-ed25519 AAAA...
gpgsign = true
gpgSign = true
```

**Format**: `ssh-ed25519`
**Program**: `/Applications/1Password.app/Contents/MacOS/op-ssh-sign`

**Implication**: User must have 1Password running and configured for SSH signing.

---

## Summary

This dotfiles repository represents a **mature, production-ready development environment** with:

✓ **Modularity** - Configs split by purpose, easy to extend
✓ **Automation** - One-command setup (`script/setup`) and updates (`rcup`)
✓ **Modern tooling** - Contemporary replacements for Unix classics
✓ **Multi-language** - Ruby, Python, Go, Rust, JavaScript, Elixir support
✓ **Extensibility** - Local override pattern throughout
✓ **Productivity** - Fuzzy finding, autojump, vim-test, Graphite workflow
✓ **Consistency** - Clear conventions and patterns

**Key Philosophy**:
- **Prefer configuration over customization** - Use standard tools well
- **Optimize for daily workflows** - Fast shell, quick navigation, efficient git
- **Maintain flexibility** - Local overrides for machine-specific needs
- **Embrace modern tools** - bat, fd, dust, fzf, Graphite over legacy alternatives

When working with this repository, prioritize understanding existing patterns over introducing new ones, and always test changes before committing.
