# Contributing

Thanks for helping improve this project!

## Quick start
1. Fork the repository and create a branch (`git checkout -b my-change`).
2. Edit the files. There is no build step: open `index.html` in a browser and refresh.
3. Test on desktop and on a phone-sized window, and with reduced motion on if you touch animations.
4. Open a pull request describing what changed and why.

## Guidelines
- Keep it dependency-free: plain HTML, CSS and JavaScript.
- Keep text short and simple; this site is for beginners.
- New explanation cards: copy an existing `<div class="p x" data-g="...">` line. Strands, dragging and reveal work automatically.
- Run `node --check js/app.js js/duck.js` before submitting to catch syntax errors.
- Do not commit generated or downloaded files.

## Reporting bugs
Open an issue with your browser, device, what you did, and what you expected.
