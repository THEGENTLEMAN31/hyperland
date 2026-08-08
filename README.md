# Config complète (branche caelestia)

Config actuelle de la machine (Hyprland + GTK sombre + palette caelestia).

## Restaurer sur un autre PC

```bash
git clone git@github.com:THEGENTLEMAN31/hyperland.git ~/hyperland
cd ~/hyperland && git checkout caelestia
```

Puis copier les fichiers :

```bash
# Hyprland
cp *.conf ~/.config/hypr/
cp wallpaper.png ~/.config/hypr/
cp -r scheme ~/.config/hypr/
# Thèmes GTK
cp -r gtk-3.0 ~/.config/
cp -r gtk-4.0 ~/.config/
# Palette caelestia
cp -r caelestia ~/.config/
```

Puis `hyprctl reload`.

## Sombre GTK (important)
Le thème GTK doit exister sinon les apps retombent en clair :
`gsettings set org.gnome.desktop.interface gtk-theme Adwaita` (+ `gtk-application-prefer-dark-theme=true` dans `~/.config/gtk-3.0/settings.ini`).
