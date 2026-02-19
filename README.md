# Catppuccin SDDM Theme for CachyOS

![Screenshot](catppuccin-cachyos/Screenshots/screenshot.png)

## Dependencies

Make sure you have these packages installed:

- `sddm`
- `qt6-base`
- `qt6-declarative`
- `qt6-svg`

## Installation

1.  **Clone the repo** to your machine:

    ```bash
    git clone https://github.com/unindented/catppuccin-cachyos-sddm-theme.git
    cd catppuccin-cachyos-sddm-theme
    ```

2.  **Move the theme folder** to where SDDM expects it:

    ```bash
    sudo cp -r catppuccin-cachyos /usr/share/sddm/themes/
    ```

3.  **Activate it!**
    Open (or create) `/etc/sddm.conf.d/theme.conf` and add:

    ```ini
    [Theme]
    Current=catppuccin-cachyos
    ```

    _Tip: You can test how it looks without logging out:_

    ```bash
    sddm-greeter-qt6 --test-mode --theme /usr/share/sddm/themes/catppuccin-cachyos
    ```

## Customization

You can edit the configuration file
`/usr/share/sddm/themes/catppuccin-cachyos/theme.conf.user`, and add your overrides under the `[General]` section:

```ini
[General]
# Change your wallpaper (absolute path)
background=/path/to/your/custom/wallpaper.jpg

# Adjust background blur strength
# Options: 0.0 (None), 0.5 (Medium), 1.0 (Strong/Default)
BlurStrength=1.0
```

> [!NOTE]
> The "Change Background" button in KDE System Settings is also fully supported!

## Credits

Based on the work of Guidobelix and Djalel (sniper1720).

## License

This project is licensed under the **Creative Commons Attribution-ShareAlike 3.0 (CC-BY-SA 3.0)**. Feel free to share and adapt it! See the [LICENSE](catppuccin-cachyos/LICENSE) file for more details.
