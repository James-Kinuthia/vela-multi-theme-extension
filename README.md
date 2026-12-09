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

## Recommended fonts

Vela themes are designed to pair well with these two monospace fonts:

- **Cascadia Code** has clean letterforms and programming ligatures.
- **IBM Plex Mono** is a crisp, slightly warmer alternative.

Fonts are not bundled, so install them separately and then set your editor font in Settings (JSON):

```json
{
  "editor.fontFamily": "'Cascadia Code', 'IBM Plex Mono', Consolas, monospace",
  "editor.fontLigatures": true
}
```

VS Code color themes can't set font families, so Vela leaves this preference untouched.

VS Code color themes cannot set editor font families, so Vela leaves that user preference untouched.

## Icon set

The icon theme uses original, compact SVG glyphs for common languages, configuration files, documentation, assets, source folders, and tests. Icons are inspired by the clear file-type metaphors of Material-style icon themes, not copied from another extension.

## Development

This is a declarative extension with no runtime dependencies or build step. Validate the JSON files with `node -e` and package with `vsce package`.

## License

MIT. See [LICENSE](LICENSE).
