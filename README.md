# Vela Themes & Material Icons

An original VS Code theme collection shaped by the supplied palettes: electric market violet, deep botanical green, arctic blue, velvet plum, and expressive monochrome. It includes a custom Material-inspired file and folder icon set. All included artwork is authored for Vela; it does not bundle assets from Material Theme Icons.

## Color themes

| Theme | Character |
| --- | --- |
| Vela Market Afterdark | High-contrast black with vivid trading-floor violet |
| Vela Verdant Depths | Layered forest greens with mint accents |
| Vela Arctic Harbor | Deep harbor blue with crisp glacial highlights |
| Vela Kettle Black | Smoky black, slate, and cool silver |
| Vela Moon Spectrum | Near-black monochrome with soft grey contrast |
| Vela Velvet Signal | Black plum, bruised violet, and lilac |
| Vela Plum Static | Nocturnal burgundy and luminous violet |
| Vela Goodnotes Graphite | Neutral charcoal and paper-grey syntax |

## Install and choose a theme

1. Open this folder in VS Code and run **Developer: Install Extension from Location...**, selecting the repository folder.
2. Run **Preferences: Color Theme** and choose a Vela theme.
3. Run **Preferences: File Icon Theme** and choose **Vela Material Icons**.

For packaging and Marketplace publishing, install the VS Code Extension Manager (`@vscode/vsce`) and run `vsce package`.

## Typography

Vela's suggested three-font pairing is:

- **Space Grotesk** for headings and UI accents.
- **IBM Plex Mono** for editor text and code.
- **DM Sans** for readable interface and documentation text.

Fonts are system-installed choices, not bundled assets. Install them separately, then set the editor font in VS Code Settings (JSON), for example:

```json
{
  "editor.fontFamily": "'IBM Plex Mono', 'Cascadia Code', monospace",
  "editor.fontLigatures": true
}
```

VS Code color themes cannot set editor font families, so Vela leaves that user preference untouched.

## Icon set

The icon theme uses original, compact SVG glyphs for common languages, configuration files, documentation, assets, source folders, and tests. Icons are inspired by the clear file-type metaphors of Material-style icon themes, not copied from another extension.

## Development

This is a declarative extension with no runtime dependencies or build step. Validate the JSON files with `node -e` and package with `vsce package`.

## License

MIT. See [LICENSE](LICENSE).
