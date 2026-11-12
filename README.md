# Multi Layer Text Animation

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/multi-layer-text-animation/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

A runnable reconstruction of the animated “STELLA” text effect in the supplied screen recording.

## Effect

- Six individual letters animate in sequence: S, T, E, L, L, A.
- Each letter receives a 300 ms staggered delay.
- Layered text shadows build a colorful 3D/extruded appearance.
- The word uses italic, bold, skewed typography with a black text stroke.
- A multicolor diagonal gradient fills the viewport.
- Responsive sizing and reduced-motion support are included.

## Code identified in the video

The video clearly shows:
- HTML: six `<span>` elements inside an `<h1>`.
- CSS reset: `box-sizing: border-box`.
- Body centered with CSS Grid (`display: grid; place-items: center`).
- Gradient colors: `#051937`, `#004d7a`, `#008793`, `#00bf72`, `#a8eb12`.
- Heading: `font-weight: 900`, italic, `letter-spacing: 0.04em`, `color: deeppink`, black text stroke, `transform: skew(-10deg)`.
- Per-letter delays: 300, 600, 900, 1200, and 1500 ms.
- `animate` keyframes add five colored text-shadow layers.

## Run

No npm packages or build process are required.

```bash
python -m http.server 8000
```

Open http://localhost:8000 in your browser, or open `index.html` directly.

## Project structure

```text
multi-layer-text-animation/
├── index.html
├── style.css
└── README.md
```

## Reconstruction note

The main HTML and CSS declarations are legible in the video. This project preserves the identifiable code and adds responsive sizing, accessibility, and an `@property` declaration so the custom `--t` length can animate smoothly in modern browsers. It is a reconstruction, not a byte-for-byte export of the original CodePen.
