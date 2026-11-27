# How AI analyses the text?

An interactive, animated explainer of how a transformer-style AI reads a word: tokens, vectors, embedding space, cosine similarity, attention weights, the loss function, and Q / K matrices. Type a word and follow the steps. Cards are draggable, and the 3D vector graphs have movable arrows.

**Live demo:** add your link here (for example GitHub Pages).

## Run it

No build step and no dependencies. Open `index.html` in any modern browser. To serve it locally instead:

```
python3 -m http.server 8000
```

then visit http://localhost:8000.

## Project structure

| Path | Purpose |
|------|---------|
| `index.html` | Page structure: header, stage, panels, navigation |
| `css/style.css` | All styles and animations |
| `js/app.js` | Main logic: wires, tokenizer, steps, 3D graphs (`V3`), dragging, confetti |
| `js/duck.js` | The 3D duck (own software renderer) |

## Features

- Real GPT tokenizer (`o200k_base`) with an offline fallback
- Draggable 3D vectors with live cosine similarity
- Step-by-step animated panels, keyboard arrows for Back / Next
- Dark/light support, reduced-motion support, mobile friendly
- Plain HTML, CSS and JavaScript, no frameworks

## Third-party

The tokenizer [`gpt-tokenizer`](https://github.com/niieani/gpt-tokenizer) is loaded at run time from jsDelivr and keeps its own license. Everything else in this repository is original and MIT licensed.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Issues and pull requests are welcome.

## License

[MIT](LICENSE)
