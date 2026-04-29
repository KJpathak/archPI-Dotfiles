# archPI-Dotfiles

> Dotfiles for **archPI** — an HP ProBook 440 G4 running Arch Linux with Hyprland (Wayland).
> Themed with a Cyberpunk aesthetic. Cloneable on any base Arch Linux install.

---

## Machine Specs

| Component | Detail |
|---|---|
| Device | HP ProBook 440 G4 |
| CPU | Intel Core i5-7200U |
| RAM | ~4GB |
| GPU | Intel Integrated |
| Storage | ~61.3 GiB |
| OS | Arch Linux |
| Display Server | Wayland |

---

## Software Stack

| Role | Tool |
|---|---|
| Window Manager | Hyprland 0.54.3 |
| Terminal | Kitty |
| Status Bar | Waybar |
| App Launcher | Rofi |
| File Manager | Thunar |
| Browser | Brave |
| AUR Helper | yay |
| Network | NetworkManager + networkmanager-dmenu |
| Audio | PulseAudio |
| Disk Automount | udiskie |
| Process Monitor | btop |

---

## Theming

- **Hyprland theme:** Cyberpunk — originally from `HighCarlSagan/m-hypr-config`
- **Rofi theme:** `cyberpunk.rasi`

---

## Config File Locations

| Config | Path |
|---|---|
| Hyprland | `~/.config/hypr/hyprland.conf` |
| Waybar config | `~/.config/waybar/config.jsonc` |
| Waybar style | `~/.config/waybar/style.css` |
| Rofi theme | `~/.config/rofi/cyberpunk.rasi` |
| Hyprlock | `~/.config/hypr/hypridle.conf` |

---

## Waybar Custom Scripts

All scripts live in `~/.config/waybar/` and read from `/proc/net/dev` — no hardcoded interfaces.

| Script | Purpose |
|---|---|
| `netspeed.sh` | Combined upload + download speed |
| `netup.sh` | Upload only |
| `netdown.sh` | Download only |
| `temp.sh` | CPU temperature |
| `battery.sh` | Battery status |
| `clock.sh` | Clock display |

---

## How to Use on a Fresh Arch Install

### Prerequisites

```bash
sudo pacman -S hyprland waybar kitty rofi thunar networkmanager yay git
```

### Clone this repo

```bash
git clone https://github.com/KJpathak/archPI-Dotfiles.git
cd archPI-Dotfiles
```

### Apply dotfiles

```bash
cp -r .config/* ~/.config/
```

> ⚠️ **Important:** All config paths use `~/` — no hardcoded usernames. Should work as-is on any user.

### Restart Waybar

```bash
pkill waybar && waybar &
```

---

## Known Issues / Notes

- BIOS version P85 01.48 has a known 5-blink RAM error on boot — update via `fwupd` when possible
- If you see duplicate Hyprland entries on the login screen, remove: `sudo rm /usr/share/wayland-sessions/hyprland-uwsm.desktop`
- `plasma.desktop` may exist in `/usr/share/wayland-sessions/` as a KDE leftover — safe to remove if not using KDE

---

## Useful Commands

```bash
# Restart Waybar
pkill waybar && waybar &

# Exit to login screen
hyprctl dispatch exit

# Fix any leftover hardcoded paths from other dotfile forks
grep -rl "/home/OLDUSER/" ~/.config/ | xargs sed -i "s|/home/OLDUSER/|~/|g"

# Check Hyprland packages
pacman -Q | grep hyprland
```

---

*Setup documented: April 30, 2026*
