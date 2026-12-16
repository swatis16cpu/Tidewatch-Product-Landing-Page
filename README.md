# Tidewatch

A single-page landing page for Tidewatch, a fictional tide-tracking app for beachgoers, kayakers and anglers. It is a beginner-friendly project built with plain HTML, CSS and JavaScript, with no frameworks or build tools.

## Features

- Hero section with a live tide chart that marks the current time
- Rising or falling tide status, with the time of the next high or low
- Features list and a three-step "how it works" section
- Email signup with basic validation
- Responsive layout that works on phones and desktops
- Automatic light and dark mode

## Project structure

```
tidewatch/
├── tidewatch.html   # the whole site: HTML, CSS and JavaScript
└── README.md
```

Inside `tidewatch.html`:

| Part | What it does |
| --- | --- |
| `<style>` | Colors, fonts and layout |
| `<body>` | Page content: header, hero, features, steps, signup, footer |
| `<script>` | Draws the tide chart and handles the signup button |

## Getting started

1. Download `tidewatch.html`.
2. Double-click it to open it in your browser.
3. To make changes, open it in a code editor such as VS Code, save, and refresh the browser.

No installation is needed.

## Customizing

- **Colors:** edit the variables at the top of the CSS (`--bg`, `--ink`, `--accent`, and so on). Dark mode values are in the second block.
- **Text:** change the words inside the `<h1>`, `<h2>`, `<h3>` and `<p>` tags.
- **Tide curve:** in the script, `FIRST_HIGH` sets the time of the first high tide and `PERIOD` sets the hours between high tides.
- **Fonts:** swap the Google Fonts link in `<head>` and update the `font-family` lines in the CSS.

## Notes

- The tide data is a simple wave for demonstration. It is not real tide data and should not be used for planning.
- The signup form has no server behind it. It checks the email format and shows a message. To collect real emails, connect it to a form service or your own backend.
- Fonts load from Google Fonts. Without an internet connection the page falls back to system fonts.

## Ideas for next steps

- Connect to a real tide API such as NOAA for live data
- Add a station search
- Hook the signup form up to an email service
- Deploy for free with GitHub Pages or Netlify

## License

Free to use for learning and personal projects.
