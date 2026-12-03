# WIRED Midnight

A custom Discord theme for **Vencord**, based on [Midnight by refact0r](https://github.com/refact0r/midnight-discord).

## Preview / style

- Deep black and charcoal interface with light-gray accents
- Semi-transparent panels, background blur, and a misty mountain wallpaper embedded in the theme file
- Square corners throughout the interface
- Figtree typography and compact user panel
- Keeps Discord's semantic status colors (online, idle, DND, offline)

The wallpaper is embedded directly in the CSS, so no separate image download is required.

## Requirements

- Discord desktop
- [Vencord](https://vencord.dev/) installed and working
- Internet access on first load for the upstream Midnight base stylesheet imported by the theme

> This is a client-side custom theme. It does not work in Discord in a web browser or the unmodified official client.

## Install on Windows

1. Install Vencord from [vencord.dev](https://vencord.dev/) and restart Discord.
2. Download **[wired-midnight.theme.css](./wired-midnight.theme.css)** from this repository (open the file, then use **Download raw file**).
3. In Discord, open **User Settings → Vencord → Themes → Open Themes Folder**.
4. Move `wired-midnight.theme.css` into the folder that opened.
5. Return to **Vencord → Themes** and enable **WIRED Midnight**. If it does not appear, press `Ctrl+R` to reload Discord.

### Windows PowerShell (alternative)

```powershell
$themes = Join-Path $env:APPDATA "Vencord\themes"
New-Item -ItemType Directory -Force -Path $themes | Out-Null
Invoke-WebRequest "https://raw.githubusercontent.com/unfair1k/cleandiscord/main/wired-midnight.theme.css" -OutFile (Join-Path $themes "wired-midnight.theme.css")
```

## Install on Linux

1. Install Vencord for your Discord desktop installation from [vencord.dev](https://vencord.dev/).
2. In Discord, open **User Settings → Vencord → Themes → Open Themes Folder**. This is the safest way to locate the correct folder for native and sandboxed/Flatpak installs.
3. Download **[wired-midnight.theme.css](./wired-midnight.theme.css)** into that folder.
4. Enable **WIRED Midnight** under **Vencord → Themes**. If needed, reload Discord with `Ctrl+R`.

### Linux terminal (standard Vencord config path)

For a standard Linux Vencord installation:

```bash
mkdir -p "$HOME/.config/Vencord/themes"
curl -fL "https://raw.githubusercontent.com/unfair1k/cleandiscord/main/wired-midnight.theme.css" \
  -o "$HOME/.config/Vencord/themes/wired-midnight.theme.css"
```

If your Discord installation is sandboxed or uses a custom config directory, use **Open Themes Folder** in Vencord instead of the standard path above.

## Updating

Replace the existing `wired-midnight.theme.css` with the latest version from this repository, then reload Discord.

## Credits

- Custom theme author: **wired**
- Base theme: [Midnight](https://github.com/refact0r/midnight-discord) by **refact0r**, loaded via its published stylesheet
- Theme-specific styling, neutral grayscale palette, square-corner overrides, and embedded wallpaper are included in this repository.

## Search keywords

Vencord theme, Vencord themes, Discord theme, Discord themes, custom Discord CSS, Vencord CSS theme, Discord client customization, dark Discord theme, black Discord theme, minimalist Discord theme, Midnight Discord theme, Linux Discord theme, Windows Discord theme.

## Troubleshooting

- **Theme does not show up:** confirm the file ends in `.theme.css` and is inside the folder opened by Vencord.
- **Theme appears but styling is missing:** check your internet connection; the upstream Midnight stylesheet is imported from GitHub Pages.
- **Changes do not appear:** reload Discord with `Ctrl+R`.
- **Discord update broke the theme:** check for an updated Midnight base stylesheet and a compatible Vencord release.
