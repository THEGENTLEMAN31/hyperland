# Mémo configuration (arch + hyprland + caelestia)

## Hyprland — fenêtres, raccourcis, démarrage
- `~/.config/hypr/hyprland.conf` — général, env, bordures, animations
- `~/.config/hypr/keybinds.conf` — raccourcis clavier
- `~/.config/hypr/autostart.conf` — programmes au démarrage
- `~/.config/hypr/monitors.conf` — écrans / résolutions
- `~/.config/hypr/windowrules.conf` — règles fenêtres

Après une modif : `hyprctl reload`

## Thème GTK (couleur des apps)
- `~/.config/gtk-3.0/settings.ini` — thème GTK3
- `~/.config/gtk-4.0/settings.ini` — thème GTK4
- `gsettings set org.gnome.desktop.interface gtk-theme <nom>` — pareil (a priorité)
- Thèmes installés : `ls /usr/share/themes/` — le thème DOIT exister sinon GTK retombe en clair

Règle d'or du jour : thème configuré mais non installé = app en clair.

## Couleurs caelestia
- Palette / ton thème → appli caelestia (génère fonds + couleurs)

## Sombre sous Hyprland (fix Lutris, le 08/08)
- `gsettings set org.gnome.desktop.interface gtk-theme Adwaita`
- `~/.config/gtk-3.0/settings.ini` : `gtk-theme-name=Adwaita` + `gtk-application-prefer-dark-theme=true`
- Breeze/Breeze-Dark dépendent du module KDE (absent sous Hyprland) → ne pas utiliser
- Option sombre moderne : `sudo pacman -S adw-gtk-theme` puis `gsettings set org.gnome.desktop.interface gtk-theme adw-gtk3-dark`

## Astuces
- Vérifier une app : screenshot `grim -t png /tmp/x.png` + mesure de pixels
- Ne jamais `pkill -f lutris` dans une commande (auto-match) — utiliser `ps aux | grep [l]utris` puis kill par PID
