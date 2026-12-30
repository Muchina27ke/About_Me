# About Me — portfolio site

Source for my personal portfolio: **[about-me-eta-ebon.vercel.app](https://about-me-eta-ebon.vercel.app/)**

A single-page site built with plain HTML, CSS and JavaScript. No framework and no build step.

## Features

- Dark and light themes, remembered between visits and following the OS preference by default
- Animated network-graph background drawn on a canvas
- Interactive terminal and a command palette for keyboard navigation
- Projects, experience, skills and contact sections
- Responsive layout

## Structure

```
index.html   Page content
index.css    Styles and themes
main.js      Theme, canvas animation, terminal, command palette
```

## Running locally

```bash
git clone https://github.com/Muchina27ke/About_Me.git
cd About_Me
python3 -m http.server 8000   # then open http://localhost:8000
```

Deployed on Vercel from the `main` branch.
