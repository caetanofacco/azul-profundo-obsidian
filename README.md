# Azul Profundo for Obsidian

A minimalist dark theme in deep blue for Obsidian. "Azul Profundo" means "Deep Blue" in Portuguese.

Made by [Caetano Facco da Rosa](https://caetanofacco.com). Also available for Firefox, Thunderbird and VS Code in the [azul-profundo](https://github.com/caetanofacco/azul-profundo) repository.

![Obsidian with the Azul Profundo theme](imagens/obsidian.png)

## Installation

1. In **Settings > Appearance**, select the dark mode.
2. Under **Themes**, click **Manage**, search for **Azul Profundo** and click **Install and use**.

To install it manually, download `manifest.json` and `theme.css` from [Releases](https://github.com/caetanofacco/azul-profundo-obsidian/releases), place both in a folder named `Azul Profundo` inside `.obsidian/themes` in your vault, and select the theme in **Settings > Appearance**.

The theme applies to dark mode. Light mode keeps Obsidian's default colors.

## Customization

The theme has no Style Settings options. To change a color, create a CSS snippet in `.obsidian/snippets` and override the variable you want:

```css
body.theme-dark {
    --background-primary: #05071a;
}
```

Then enable the snippet in **Settings > Appearance > CSS snippets**.

## Screenshots

### Code and tables

![Obsidian note with a table and code](imagens/obsidian-codigo.png)

### Callouts

![Obsidian callouts](imagens/obsidian-destaques.png)

### Graph

![Obsidian note graph](imagens/obsidian-grafo.png)

## License

[MIT](LICENSE)
