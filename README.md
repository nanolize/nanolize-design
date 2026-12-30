# Nanolize Design

**[Open the typography and color guide](https://nanolize.github.io/nanolize-design/)** · English and Simplified Chinese

Use the guide to choose colors, check contrast, and compare type at actual interface sizes. It shows dark and light themes on the same page.

The guide opens in English. Use the language button in the upper right to switch between English and Simplified Chinese. The guide keeps your place and remembers your choice when browser storage is available.

## Find a style

- **Color.** Explore five [12-step scales](https://nanolize.github.io/nanolize-design/#colour), then use the [token table](https://nanolize.github.io/nanolize-design/#use) to pick a color by role. For example, `--green` uses step 9 for text on dark surfaces and step 11 on light surfaces. The fill token `--green-f` stays at step 9.
- **Contrast.** Read the [contrast tables](https://nanolize.github.io/nanolize-design/#contrast) across page, card, and component backgrounds. Red values fall below the threshold for that row. For body text, look for a ratio of at least 4.5 to 1.
- **Type.** Compare the [type samples](https://nanolize.github.io/nanolize-design/#type) for Source Serif 4 headings, DM Sans body text, and Geist Mono code. The [size samples](https://nanolize.github.io/nanolize-design/#sizes) show weight, line height, and spacing. Body text uses `--text-6` (1.0625rem).

## Use the styles

Load both stylesheets and keep the `fonts/` directory next to `type.css`. This example assumes your HTML file sits alongside the stylesheets.

```html
<link rel="stylesheet" href="colors.css">
<link rel="stylesheet" href="type.css">

<section data-theme="light" style="background: var(--panel); color: var(--ink); padding: 1rem">
  <h2 class="t-title">Build summary</h2>
  <p class="t-body" style="color: var(--green)">All checks passed.</p>
</section>
```

Change `data-theme` to `"dark"` to compare the same component on a dark panel. Dark is the default. The [font inventory](https://nanolize.github.io/nanolize-design/#files) lists the seven local WOFF2 files. Chinese text uses system fonts.

## Preview locally

The local preview requires Git and Python 3.

```sh
git clone https://github.com/nanolize/nanolize-design.git
cd nanolize-design
python3 -m http.server --bind 127.0.0.1 --directory docs 8000
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) with JavaScript enabled to see the swatches and tables. Stop the server with Ctrl+C.

## Edit and publish

- Edit [index.html](docs/index.html) for the samples and the JavaScript that renders the tables.
- Keep [colors.css](docs/colors.css) and [palette.js](docs/palette.js) in sync. The page uses the CSS for its interface and the data for swatches and contrast calculations. Both files are ready to use without a build step.
- Edit [type.css](docs/type.css) for font faces, sizes, and text styles.

Before submitting a change, check all six section links on a phone and a desktop. Verify that both themes show all 12 steps per scale and that the contrast tables contain numbers. GitHub Pages publishes [`docs/`](docs/) from `main`.

## Credits and license

ggeeyyi created the original guide. The palette draws on NVIDIA Green, NVIDIA Elements, and the Radix Colors scales.

The project's original code and documentation are licensed under the [Apache License 2.0](LICENSE). The bundled fonts retain their authors' copyrights and the [SIL Open Font License 1.1](docs/fonts/README.txt).
