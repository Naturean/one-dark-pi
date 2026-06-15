# One Dark Pi

A One Dark theme for [Pi coding agent](https://github.com/earendil-works/pi). Deep contrast, warm accents, comfortable for long coding sessions.

## Installation

### Global (recommended)

Copy the theme file to your global Pi themes directory:

```bash
mkdir -p ~/.pi/agent/themes
cp one-dark-pi.json ~/.pi/agent/themes/
```

### Project-local

Copy the theme into your project:

```bash
mkdir -p .pi/themes
cp one-dark-pi.json .pi/themes/
```

## Usage

Open Pi and run `/settings` (or edit `~/.pi/agent/settings.json` directly):

```json
{
  "theme": "one-dark-pi"
}
```

## Color Palette

| Token    | Color     | Preview                    |
| -------- | --------- | -------------------------- |
| `gray1`  | `#abb2bf` | Foreground text            |
| `gray2`  | `#7f848e` | Muted text                 |
| `gray3`  | `#636d83` | Dim text                   |
| `gray4`  | `#5c6370` | Borders, comments          |
| `gray5`  | `#383d47` | User message bg            |
| `gray6`  | `#2f2e3b` | Selected / tool-pending bg |
| `blue`   | `#61afef` | Links, functions           |
| `red`    | `#e06c75` | Errors, variables          |
| `green`  | `#98c379` | Success, strings           |
| `yellow` | `#e5c07b` | Warnings, headings, types  |
| `purple` | `#c678dd` | Keywords                   |
| `cyan`   | `#56b6c2` | Accent, operators, bullets |
| `orange` | `#d19a66` | Numbers, inline code       |

Background colors for HTML export:

| Token    | Color     |
| -------- | --------- |
| `pageBg` | `#21252b` |
| `cardBg` | `#282c34` |
| `infoBg` | `#3c3728` |

## License

MIT
