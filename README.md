<div align="center">

# `~/solve`

**Hard problems, made simple.**  
Minimal personal homepage & thoughts log for **Moein Siami**.

[![Zero Dependencies](https://img.shields.io/badge/dependencies-zero-3b82f6?style=flat-square&labelColor=030712)](./index.html)
[![Stack](https://img.shields.io/badge/HTML%20%C2%B7%20CSS%20%C2%B7%20Canvas-60a5fa?style=flat-square&labelColor=030712)](./index.html)
[![Mobile Ready](https://img.shields.io/badge/mobile-responsive-1d4ed8?style=flat-square&labelColor=030712)](./index.html)

</div>

---

## Pages

| Page | Path | Description |
| :--- | :--- | :--- |
| **`~/solve`** | [`index.html`](./index.html) | Minimal hero, rotating terminal thoughts, interactive water-drop dot field, and direct contact links. |
| **`~/mind`** | [`mind.html`](./mind.html) | Short, unpolished notes (`$ cat thoughts.log`) over a calmer ambient dot-wave canvas. |

## Highlights

- **Interactive Canvas Field** — Flowing dot-wave background with desktop cursor ripples and tap/click water-drop shockwaves.
- **Zero Dependencies, Zero Build Step** — Two self-contained HTML files with vanilla CSS and JavaScript. No frameworks, no bundlers.
- **Terminal Aesthetic** — Deep midnight palette (`#030712`), electric blue accents (`#3b82f6` / `#60a5fa`), `Inter Tight` + `JetBrains Mono` typography.
- **Thoughtful Details** — Typing motto loop, one-click `mailto:` with automatic clipboard copy & toast feedback, subtle film grain, and safe-area mobile support.

## Project Structure

```text
.
├── index.html   # ~/solve — landing page
├── mind.html    # ~/mind  — short notes log
└── README.md
```

## Run Locally

No installation or build required — just open `index.html` in your browser, or serve the folder with any static server:

```bash
npx serve .
# or
python -m http.server 8000
```

## Adding a Thought

Open [`mind.html`](./mind.html) and paste a new `<li>` block at the top of `<ol class="notes">`:

```html
<li>
  <time>2026.12.02</time>
  <p>Your sentence here. Wrap a word in <em>em</em> to highlight it in blue.</p>
</li>
```

---

<div align="center">

<sub>
  <a href="mailto:moeinsiami.dev@gmail.com">moeinsiami.dev@gmail.com</a> ·
  <a href="https://github.com/Moeinsiami">GitHub</a> ·
  <a href="https://www.linkedin.com/in/moeinsiami/">LinkedIn</a>
</sub>

</div>
