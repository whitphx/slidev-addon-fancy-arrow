# slidev-addon-fancy-arrow

Slidev addon for adding fancy arrows to your slides, powered by [Rough.js](https://roughjs.com/).

[![NPM Version](https://img.shields.io/npm/v/slidev-addon-fancy-arrow)](https://www.npmjs.com/package/slidev-addon-fancy-arrow)

[![Cover image](./assets/cover.png)](https://slidev-addon-fancy-arrow.pages.dev/)

[👉 Check out the demo and docs](https://slidev-addon-fancy-arrow.pages.dev/).

## Installation

```bash
npm install slidev-addon-fancy-arrow
```

## Slidev configuration

Add the `addons` option in your [headmatter](https://sli.dev/custom/#headmatter) with `fancy-arrow`:

```yml
---
addons:
  - fancy-arrow
---
```

See also: https://sli.dev/guide/theme-addon#use-addon

## Usage

[👉 Check out the demo and docs](https://slidev-addon-fancy-arrow.pages.dev/).

### Absolute positions

```html
<FancyArrow from="(10, 20)" to="(30, 40)" />
```

### Snapped to elements

#### Bind to elements via selectors

```html
<div data-id="anchor1" m-8>anchor1</div>
<div data-id="anchor2" m-8>anchor2</div>
<FancyArrow from="[data-id=anchor1]" to="[data-id=anchor2]" />
<FancyArrow from="[data-id=anchor1]@bottom" to="[data-id=anchor2]@top" />
```

The selector can be any valid CSS selector. It is matched only inside the slide that contains the `<FancyArrow>`, and the first matching element on that slide is used. So a value such as `data-id="anchor1"` only has to be unique within one slide: other slides can reuse it, and an arrow never snaps to an element on another slide, even when Slidev renders several slides at once (presenter mode, overview, export).

We use `data-id` rather than `id` in these examples because HTML requires an `id` to be unique in the whole document, and Slidev puts several slides, or several copies of the same slide (presenter mode shows the current slide and the next one), in one document. An `id` selector such as `#anchor1` would still snap to the right element, because the lookup is scoped to the slide, but the duplicated IDs make the document invalid and can confuse anything else that looks IDs up across the whole page, such as `document.getElementById()`, `#anchor` links or `#id` CSS rules.

#### Snap to a line of a code block

A line specifier `{n}` after the selector snaps to a line of the code block the selector matches, instead of to the code block as a whole. Lines are counted from `1`, the same way Slidev's own [line highlighting](https://sli.dev/features/line-highlighting) counts them.

````md
```js {*}{'data-id':'code'}
for (const item of items) {
  console.log(item);
}
```

<FancyArrow from="[data-id=note]@left" to="[data-id=code]{2}@right" />
````

`{n-m}` snaps to the box that covers a range of lines, and `{n,m-o}` takes several lines or ranges at once.

```html
<FancyArrow to="[data-id=code]{2-4}" from="(500, 300)" />
<FancyArrow to="[data-id=code]{1,3-4}" from="(500, 300)" />
```

A line specifier on its own takes the first code block on the slide, which is all a slide with a single code block needs.

```html
<FancyArrow to="{2}@right" from="(500, 300)" />
```

The long form is `line1` and `line2`, alongside `q1`/`q2` and `pos1`/`pos2`.

```html
<FancyArrow q2="[data-id=code]" line2="2" pos2="right" x1="500" y1="300" />
```

#### Define the snapped elements via `tail` and `head` slots

```html
<FancyArrow>
  <template #tail>
    <span m-8>Tail</span>
  </template>
  <template #head>
    <span m-8>Head</span>
  </template>
</FancyArrow>
```

### Configure the styles

```html
<FancyArrow
  color="orange"
  width="4"
  line-style="dashed"
  two-way
  head-type="polygon"
  head-size="40"
  roughness="2"
  bowing="0.5"
  seed="42"
  arc="0.5"
  from="(100, 200)"
  to="(300, 400)"
/>
```

#### Color

`color` accepts either a [UnoCSS](https://unocss.dev/) color token or a plain CSS color value.

```html
<FancyArrow color="orange" from="(100, 200)" to="(300, 400)" />
<FancyArrow color="#ff8800" from="(100, 200)" to="(300, 400)" />
<FancyArrow color="var(--my-color)" from="(100, 200)" to="(300, 400)" />
<FancyArrow color="rgb(255 136 0)" from="(100, 200)" to="(300, 400)" />
```

A UnoCSS token takes effect only when UnoCSS generates the matching `text-*` utility, and it does not always do so for a token that appears in this prop alone. To force one, add it to `safelist` in your deck's `uno.config.ts`, or use it as a class somewhere in the deck.

A CSS color value has no such caveat, so prefer it when a token has no effect. Note that for a name that is both a CSS color and a UnoCSS token, such as `orange` or `lime`, the token wins wherever UnoCSS generated the utility, so reach for an unambiguous form like `#a3e635` or `var(--my-color)` when the exact color matters.

#### Line style

`line-style` accepts `solid` (the default), `dashed`, or `dotted`.

```html
<FancyArrow line-style="dashed" from="(100, 200)" to="(300, 400)" />
<FancyArrow line-style="dotted" from="(100, 200)" to="(300, 400)" />
```

The dash pattern scales with `width`, and applies to the line only so that the arrow head stays readable at any size.

#### Stacking order

Set `z-index` with a class or inline style on `<FancyArrow>` to draw the arrow above or below other positioned elements. The arrow's SVG and its label both inherit the wrapper's `z-index`, so the label stays on top of the line.

```html
<FancyArrow from="[data-id=anchor1]" to="[data-id=anchor2]" class="z-15" />
<FancyArrow from="(100, 200)" to="(300, 400)" style="z-index: 15" />
```

### Animation

An arrow draws itself once each time it appears. Once it has finished drawing, an arrow whose endpoints move follows them without drawing itself again for as long as it stays on screen.

#### Animation properties

```html
<FancyArrow from="(100, 200)" to="(300, 400)" duration="1000" delay="500" />
```

#### Disable animation

```html
<FancyArrow from="(100, 200)" to="(300, 400)" static />
```

## Development

```bash
pnpm install
pnpm dev     # live demo at http://localhost:3030
pnpm test
pnpm lint
```

`scripts/screenshot.js` renders a slide from a running dev server to a PNG, for environments with no browser to open the slides in.

```bash
node scripts/screenshot.js 3                    # writes screenshots/slide-3.png
node scripts/screenshot.js 3 shot.png --clicks 2
```

It reads the dev server at `http://localhost:3030` unless `--url` says otherwise, and it drives whichever Chrome it finds on the machine, or the one `CHROME_PATH` points at. Where there is none, `npx @puppeteer/browsers install chrome@stable --path ~/.cache/chrome` downloads one and prints the path to set `CHROME_PATH` to.
