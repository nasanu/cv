# Nathan Brown: portfolio

**Senior front-end lead · AI-assisted development** · Tokyo

**Live site: [kidshibuya.io](https://kidshibuya.io/)** (best with sound on)

[Resume (PDF)](content/NathanBrown_CV_2026.pdf) · [Resume (Word)](content/NathanBrown_CV_2026.docx) · [LinkedIn](https://www.linkedin.com/in/kidshibuya/) · [Formula Digital](https://formula-digital.io/)

![A white Lamborghini Countach on a neon highway at night, beside a wireframe city, under a striped retrowave sun](images/og.jpg)

My CV as an arcade game. Insert a coin and a white Countach drives down a neon retrowave highway, stopping at a billboard for each part of my story:

| Billboard | What's there |
|---|---|
| **ME** | Who I am, how this site is built, and links to my resume and LinkedIn |
| **LATEST BUILD** | [Formula Digital](https://formula-digital.io/), a sim racing gear and games database I designed and built solo in about a week, with AI features built on Claude |
| **LEET SKILLS** | Leading front-end teams at Rakuten and Asurion: superapp mini-apps for 6M+ daily users, an email client, and dashboards refactored to load faster and ship smaller |
| **THE HUMAN** | Cycling, YouTube and travel |

## Why build it like this

Not everything needs to be a React app. The whole site is one web component written in plain HTML, CSS and JavaScript:

- **No dependencies and no build step.** No npm, no framework, no bundler. The repo is what gets served.
- **100s in Lighthouse** for performance, accessibility and best practices, plus a perfect PageSpeed Insights score.
- **The scene is mostly CSS.** The road, the barriers and the car's spinning wheels are divs with 3D transforms and animations. The billboards are 64 × 32 pixel art drawn on canvas.
- **The music drives the city.** The skyline is an equaliser fed by the Web Audio API, and in vibe mode the car stretches to the beat.
- **Accessible.** It works by keyboard, touch or mouse. Screen readers hear each change of state through a live region, and motion is cut back for people who ask for reduced motion.
- **Works on phones.** Touch and swipe controls, full screen in landscape, and text that follows the phone's own text size setting.

I build by hand and with AI coding tools, and I review everything that ships.

## Running it

Serve the folder with any static server and open it, for example:

```sh
python -m http.server
```

Opening `index.html` straight from disk mostly works too, but the equaliser needs the music to come from a server. Every push to `master` deploys to GitHub Pages ([.github/workflows/pages.yml](.github/workflows/pages.yml)).

## How it's put together

- [index.html](index.html): the full screen page, its metadata, share previews and structured data, and what each billboard's panel says (as plain HTML, so search engines and browsers without JavaScript can read it)
- [robots.txt](robots.txt) and [sitemap.xml](sitemap.xml): for search engines
- [lib/lambo.js](lib/lambo.js): the `<fn-lambo>` web component, which is the whole scene, its controls and the text panels
- [images/](images/) and [music/](music/): pictures, videos and the soundtrack
- [content/](content/): the resume as PDF and Word

### Editing the panels

The panels' content is the `<main class="cv">` in [index.html](index.html), one `<section>` per billboard, in driving order. The scene reads it (`readTables` in [lib/lambo.js](lib/lambo.js)) and hides it; without JavaScript it is shown as a plain page. A section holds:

- `<h2>`: the panel's title (shown in capitals)
- `<ol class="scores">`: the high score list, an `<li>` of two `<span>`s (name, score) per row
- `<p>`: paragraphs, links and all
- `<figure>`: one picture, video or audio with its `<figcaption>`, full width in its place. A video can add `data-thumb` (seconds) to choose its preview frame. Give pictures `loading="lazy"` and videos `preload="none"`, so the hidden copy doesn't download them.
- `<div class="gallery">`: several `<figure>`s side by side
- `<ul class="links">`: buttons under the text, an `<a>` each with `data-type` `download`, `youtube` or `link`

Paragraphs and media appear in the order they're written.

Each billboard's pixel art is drawn in `FnLambo.arts` in [lib/lambo.js](lib/lambo.js), at the same position as its section in `index.html`.

### Screens

- **Initial screen:** INSERT COIN, with my name and role. The car waits on an empty road.
- **Start mode:** after the first press, the car drives to each billboard and shows its panel.
- **Vibe mode:** the VIBE MODE switch (top right). The music plays, the skyline equaliser lights up and the car cruises at turbo speed, with no panels.
