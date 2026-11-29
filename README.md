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

- [index.html](index.html): the full screen page, its metadata and share previews
- [lib/lambo.js](lib/lambo.js): the `<fn-lambo>` web component, which is the whole scene, its controls and the text panels
- [content/tables.js](content/tables.js): what each billboard's panel says, kept apart from the code so it can be edited on its own
- [images/](images/) and [music/](music/): pictures, videos and the soundtrack
- [content/](content/): the resume as PDF and Word

### Editing the panels

Each entry in [content/tables.js](content/tables.js) is one billboard, in driving order:

- `title` and `scores`: the panel's heading and its high score list
- `text`: paragraphs. An entry can instead be one media item, shown full width in its place, or a list of media items, shown side by side.
- `media`: a gallery of `{ type: "image" | "video" | "audio", file, subtitle }`. A video can add `thumb` (seconds) to choose its preview frame.
- `text2`: more paragraphs after the gallery
- `links`: buttons of type `download`, `youtube` or `link`

Each billboard's pixel art is drawn in `FnLambo.arts` in [lib/lambo.js](lib/lambo.js), at the same position as its entry in `tables.js`.

### Screens

- **Initial screen:** INSERT COIN, with my name and role. The car waits on an empty road.
- **Start mode:** after the first press, the car drives to each billboard and shows its panel.
- **Vibe mode:** the VIBE MODE switch (top right). The music plays, the skyline equaliser lights up and the car cruises at turbo speed, with no panels.
