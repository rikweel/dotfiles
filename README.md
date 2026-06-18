# Dotfiles

Portable cross-platform dotfiles for:

- Windows host with WSL2 for work
- macOS for personal use

## Architecture

- Windows stays a thin host layer.
- WSL2 and macOS hold the real shell/editor/tooling environment.
- `chezmoi` is the source of truth for machine bootstrap.

## Scope

- This repo manages personal tooling only.
- It intentionally excludes job, client, employer, and project-specific shell shortcuts or workflow code.
- Put machine-local or work-only shell snippets in `~/.config/zsh/local/*.zsh`.

## Git Identity

- Managed Git identity is personal only.
- Use unmanaged local overrides or per-repository Git config for work identity.

## Bootstrap

### WSL2

1. Install `chezmoi`.
2. Run `chezmoi init --apply <repo-url>`.
3. Run `chezmoi apply` again after changing template data if needed.
4. Package installation is opt-in. Use `CHEZMOI_INSTALL_PACKAGES=1 chezmoi apply` when you want bootstrap scripts to install packages.

Example install:

```bash
sh -c "$(curl -fsLS get.chezmoi.io)" -- init --apply <repo-url>
```

### Windows

1. Put portable `alacritty.exe` in `%LOCALAPPDATA%\Programs\alacritty\alacritty.exe`.
2. Optionally put `chezmoi.exe` somewhere on your user `PATH`.
3. Run `chezmoi init --apply <repo-url>` from PowerShell to materialize `%APPDATA%\alacritty\alacritty.toml`.
4. Use `windows-install-packages.ps1` manually if you want the helper instructions for Windows setup.

If `chezmoi.exe` is not installed yet, the manual minimum is to copy the rendered Alacritty config into `%APPDATA%\alacritty\alacritty.toml`.

### macOS

1. Install Homebrew.
2. Install `chezmoi`.
3. Run `chezmoi init --apply <repo-url>`.
4. `brew bundle --file ~/.Brewfile` runs from the bootstrap script when Homebrew is present.
5. Package installation is opt-in. Use `CHEZMOI_INSTALL_PACKAGES=1 chezmoi apply` when you want bootstrap scripts to install packages.

## Notes

- Notes live in a separate repository.
- On WSL2 and macOS, `chezmoi` clones `git@github.com:rikweel/obsidian-notes.git` into `~/notes`.
- Windows skips notes cloning because it is treated as a thin host layer.
- `zk` is configured to use that location.
- If you prefer HTTPS over SSH for cloning, change `notes_repo` in `.chezmoi.toml.tmpl`.

## Current defaults

- shell: `zsh` with `oh-my-zsh`
- terminal: `alacritty`
- multiplexer: `tmux`
- editor: `neovim`
- notes: `zk` + Obsidian repo

## TODO

- Add `oh-my-zsh` bootstrap for clean machines.
- Improve Linux and macOS package bootstrap.
- Add `zk` installation to Linux bootstrap.
- Automate or better document font installation on Windows.
