# Dotfiles

Here are my opinionated, slightly chaotic, and hopefully functional dotfiles. I’m running them on Hyprland because I like a setup that stays out of my way and lets me focus on real work instead of fighting the OS like it owes me money.

My whole ricing approach is pretty simple: keep it useful, keep it readable, and avoid turning my desktop into a full-time hobby project.

## What I use

- Window Manager: Hyprland
- Bar / status line: Waybar
- Wallpaper: wpaperd
- Notifications: swaync
- Polkit agent: hyprpolkitagent
- Terminal: Ghostty
- Shell: Zsh with Oh My Zsh
- Shell plugins: zsh-autosuggestions, zsh-syntax-highlighting, you-should-use, zsh-bat, zsh-vi-mode, autoswitch_virtualenv, autojump
- Terminal multiplexer: Tmux
- Editor: Neovim
- File tools: Yazi and Dolphin with ark
- Audio: pavucontrol
- Network: NetworkManager
- Clipboard: wl-clipboard
- Extras: atuin, git, stow
- Fonts: JetBrains Mono Nerd Font, Noto Sans, Noto Sans Mono

## Folder structure

- hypr/ – Hyprland, Waybar, and Wpaperd configuration
- ghostty/ – Ghostty configuration
- zsh/ – Zsh and Oh My Zsh configuration
- tmux/ – Tmux configuration
- nvim/ – Neovim configuration
- wallpaper/ – Wallpapers

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/dotfiles.git ~/dotfiles
cd ~/dotfiles
```

### 2. One-install setup for Arch / Manjaro

For a fresh Arch setup, the most important packages can be installed directly like this:

```bash
sudo pacman -S --needed \
  base-devel git stow unzip p7zip unrar \
  hyprland waybar wpaperd swaync hyprpolkitagent \
  ghostty zsh tmux neovim \
  yazi dolphin ark \
  pavucontrol networkmanager \
  wl-clipboard atuin autojump \
  bat ripgrep fd fzf \
  jetbrains-mono-nerd-fonts noto-fonts noto-fonts-cjk noto-fonts-emoji
```

Optional tools:

```bash
yay -S --needed lazygit carapace
```

### 3. Apply the dotfiles

This repository uses stow to keep the config files where they belong instead of scattering them around like a broken package manager. The install script also sets up the Oh My Zsh plugins and autojump.

```bash
./install.sh
stow -R ghostty hypr nvim tmux zsh
```

### 4. Install Tmux plugins

```bash
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

Inside Tmux:

- Prefix + I → install plugins
- Prefix + U → update plugins

