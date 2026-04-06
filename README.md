# Presentation Creator

Create presentations by talking to Claude Code. One HTML file with built-in drawing tools, teleprompter, and 16 slide types. No PowerPoint, no Keynote, no subscriptions.

![HTML](https://img.shields.io/badge/HTML-Single_File-E34F26?logo=html5&logoColor=white) ![Zero Deps](https://img.shields.io/badge/Dependencies-Zero-333)

## Features

- **Drawing tools** — pen (Q), rectangle (W), arrow (E), eraser (R), clear (Esc)
- **Teleprompter** — slide 0 holds your speaker notes, never shown to the audience
- **16 slide types** — title, statement, feature cards, comparison, checklist, code block, pipeline, stats, timeline, quote, CTA, and more
- **Step reveals** — cards and list items fade in one at a time on arrow press
- **Keyboard navigation** — arrow keys and spacebar
- **Dot navigation** — visual progress indicator at the bottom
- **Touch/swipe support** — works on mobile and tablets
- **Zero dependencies** — one HTML file, Google Fonts via CDN

## Quick Start

```bash
git clone https://github.com/lukejbyrne/presentation-creator.git
```

Open the HTML file in your browser. Navigate with arrow keys. Press Q and draw on any slide.

## Build With Claude Code

Open Claude Code in the project folder:

```
Create a 10-slide presentation about [YOUR TOPIC] using the template.
Follow the style guide in STYLE-GUIDE.md.
```

See [LESSON.md](LESSON.md) for the full 7-step prompt sequence and customization guide.

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| ← → | Navigate slides |
| Space | Next slide |
| Q | Pen tool (draw freehand) |
| W | Rectangle tool |
| E | Arrow tool |
| R | Eraser |
| Esc | Clear all drawings |

## Deploy

1. Rename your file to `index.html`
2. Drag to [app.netlify.com/drop](https://app.netlify.com/drop)
3. Share the URL

## Part of Build with Luke

This is one of 22 apps inside [Build with Luke](https://www.skool.com/luke). Clone it, customize it, ship it.
