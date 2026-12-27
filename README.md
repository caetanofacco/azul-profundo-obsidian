# Azul Profundo para Obsidian

Tema escuro e minimalista em azul profundo.

*A deep blue, minimalist dark theme for Obsidian.*

Feito por [Caetano Facco da Rosa](https://caetanofacco.com). Também existe para Firefox, Thunderbird e VS Code no repositório [azul-profundo](https://github.com/caetanofacco/azul-profundo).

![Obsidian com o tema Azul Profundo](imagens/obsidian.png)

## Instalar

1. Em **Configurações > Aparência**, selecione o modo escuro.
2. Em **Temas**, clique em **Gerenciar**, procure por **Azul Profundo** e clique em **Instalar e usar**.

Para instalar manualmente, baixe `manifest.json` e `theme.css` em [Releases](https://github.com/caetanofacco/azul-profundo-obsidian/releases), coloque os dois em uma pasta chamada `Azul Profundo`, dentro de `.obsidian/themes` no seu cofre, e selecione o tema em **Configurações > Aparência**.

O tema vale para o modo escuro. O modo claro continua com as cores padrão do Obsidian.

## Installation

1. In **Settings > Appearance**, select the dark mode.
2. Under **Themes**, click **Manage**, search for **Azul Profundo** and click **Install and use**.

To install it manually, download `manifest.json` and `theme.css` from [Releases](https://github.com/caetanofacco/azul-profundo-obsidian/releases), place both in a folder named `Azul Profundo` inside `.obsidian/themes` in your vault, and select the theme in **Settings > Appearance**.

## Customization

The theme has no Style Settings options. To change a color, create a CSS snippet in `.obsidian/snippets` and override the variable you want:

```css
body.theme-dark {
    --background-primary: #05071a;
}
```

Then enable the snippet in **Settings > Appearance > CSS snippets**.

## Telas

### Código e tabelas

![Nota do Obsidian com tabela e código](imagens/obsidian-codigo.png)

### Destaques

![Blocos de destaque do Obsidian](imagens/obsidian-destaques.png)

### Grafo

![Grafo de notas do Obsidian](imagens/obsidian-grafo.png)

## Licença

[MIT](LICENSE)
