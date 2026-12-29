# Love Words Flower

A 3D peony-rose made only of sentences that mean "I love you", in 117 languages, each in its own script. About 22,000 sentences gather out of the dark, form a bud and bloom above a black mirror. There is no flower model: every petal, leaf and the stem are text.

**Live: https://sujaysrd-byte.github.io/love-words-flower/**

Built with React Three Fiber, GLSL and GSAP.

## Run it

Needs [Node.js](https://nodejs.org) 18 or newer.

```bash
npm install
npm run dev
```

Open http://localhost:5173.

To build one self-contained HTML file (`dist-single/index.html`) that opens with a double-click:

```bash
npm run build:single
```

To publish the current code to the live site (needs push access):

```bash
npm run deploy
```

## Controls

- The flower grows for 30 seconds, then drag to orbit and scroll to zoom.
- Press `R` to replay.
- Add `?seek=18&pause` to the URL to freeze any moment.

## Credits

- Original project and source code: **Arpita Tech AI**. This repo is a reconstruction from their published source-code PDF.
- Fonts in `src/fonts` are subsets of Cormorant Garamond and the Noto font families, from [Fontsource](https://fontsource.org), licensed under the [SIL Open Font License 1.1](https://openfontlicense.org).
