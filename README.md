# Interactive About Me Page

An introductory front-end project built with HTML, CSS, and vanilla JavaScript. The page introduces Zehra Nilsu Ergin through three clickable fact cards and a toggle that switches between personal interests and background information.

## Features

- Three selectable cards, with the active card tracked in JavaScript.
- A toggle that replaces the cards' headings, paragraphs, and lists with a second set of facts.
- CSS class changes to represent card selection and the toggle state.
- Separate HTML, stylesheet, and JavaScript files.

## Technical focus

The project practices DOM selection, click-event listeners, state tracking, CSS class manipulation, and dynamic content updates. `script.js` uses `querySelector`, `addEventListener`, and `classList.toggle` to connect the controls to the page. It uses browser-native JavaScript without a front-end framework or build step.

## View locally

```bash
git clone https://github.com/zehraergin/about-me.git
cd about-me
```

Open `index.html` in a browser. Click a card to change the selection, then use the toggle above the cards to switch between the two sets of facts. Internet access is needed for the Google Fonts stylesheet; the browser can fall back to its available fonts.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and initial card content |
| `styles.css` | Layout and visual styling |
| `script.js` | Card selection and content-toggle behavior |

## Context

This is an early web-development exercise. The biographical text reflects when the page was originally created.
