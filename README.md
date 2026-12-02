# Dev: Dotfiles & Environment Setup

Personal dotfiles and automated development environment setup script, built around symlinking configuration files and running automated dependency scripts.

The Arch/Hyprland desktop environment is maintained separately in
[`arch-hyprland`](https://github.com/adiyatwn/arch-hyprland) so this repo can stay
portable across CLI/dev machines.

---

## 🛠️ Included Configurations

- **Neovim (`.config/nvim`)**: Custom LazyVim setup with WSL clipboard integration, Telescope, Trouble, and Screenkey.
- **Pi Coding Agent (`.config/pi/agent`)**: Custom Pi extensions (`subagents`, `askUser`, `permission-gate`) and global settings.
- **Tmux (`.config/tmux`)**: Tmux settings and navigator setup.
- **Scripts (`.local/scripts`)**: Custom helper scripts (`tmux-sessionizer`, `ready-tmux`, `find-and-open`).

---

## 🚀 Quick Start (Symlink Environment)

To set up or restore your configuration on a new machine:

```bash
# 1. Clone repository
git clone https://github.com/adiyatwn/dev.git ~/dev
cd ~/dev

# 2. Run symlink installer script
./dev-env

# Perform a dry-run first (optional)
./dev-env --dry
```

### 🖥️ Desktop Config

On Arch + Hyprland, install the desktop config from the separate repo:

```bash
git clone https://github.com/adiyatwn/arch-hyprland.git ~/arch-hyprland
cd ~/arch-hyprland
./install.sh
```

That repo owns Hyprland, Waybar, Wofi, Ghostty, Dunst, btop, themes and
wallpapers.

---

## 📦 Software & Dependency Installers (`runs/`)

Use `./run` to execute installer scripts inside `./runs/` (supports Ubuntu/Debian `apt` and Arch `pacman` automatically):

```bash
# Run all dependency installers
./run

# Run a specific installer (e.g., neovim, tmux, zsh)
./run neovim
```

Available installer scripts in `./runs/`:
- `libs`: Core development build tools (`build-essential`/`base-devel`, `cmake`, `ninja`, `ripgrep`, `fd`).
- `neovim`: Builds Neovim from source (`v0.11.5`).
- `tmux`: Installs Tmux and Tmux Plugin Manager (TPM).
- `zsh`: Configures Zsh, Oh My Zsh, Powerlevel10k, and essential plugins.
