# slidev-addon-fancy-arrow

## 0.20.5

### Patch Changes

- [#501](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/501) [`607d9c5`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/607d9c5d9f65322f16d81fa608d139c1d85b2993) Thanks [@MurzNN](https://github.com/MurzNN)! - Let a `z-index` set on `<FancyArrow>` with a class or inline style decide how the arrow stacks against other positioned elements. The arrow's SVG and its label both inherit it, so the label stays on top of the line.

## 0.20.4

### Patch Changes

- [#481](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/481) [`f4881ed`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/f4881ed57eaf500116bf2cb38616ba0b03d254cb) Thanks [@whitphx](https://github.com/whitphx)! - Support Slidev 53 and Vue Router 5 in the peer dependency ranges. With the older ranges, a Slidev 53 deck could install a second copy of Vue Router just for this addon, which Slidev does not merge with its own. FancyArrow then could not see Slidev's router and fell back to the `?print` query alone, so it missed the `/export` page and did not follow navigation. With one shared router, print mode is detected in full again.

## 0.20.3

### Patch Changes

- [#459](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/459) [`a570631`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/a570631c069753795201d5d887cd0737ed71820b) Thanks [@MurzNN](https://github.com/MurzNN)! - Guard `useIsPrintMode()` when `useRoute()` is undefined so FancyArrow no longer blanks slides during Slidev preload/HMR.

## 0.20.2

### Patch Changes

- [#450](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/450) [`69936ca`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/69936caa8f5c8bdaf714286c36362ab0b7869b56) Thanks [@MurzNN](https://github.com/MurzNN)! - Avoid importing `@slidev/client` barrel APIs that pull `#slidev/slides`, which closed an HMR circular import and forced a full page reload on every `slides.md` edit.

## 0.20.1

### Patch Changes

- [#436](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/436) [`7fc62b7`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/7fc62b75c1dc8e00dec81099dc751eabd1bf0da1) Thanks [@whitphx](https://github.com/whitphx)! - Anchor an arrow to the slide it is on rather than to whatever the browser gives its SVG as a containing block, so positions stay right wherever the arrow sits in the markup. An arrow inside a positioned or transformed element, such as `<div class="relative">` or a `v-drag` container, used to draw `x1`/`y1`, `from="(x, y)"` and percentage positions offset by that element's own position, and to snap at the wrong scale when something between the slide and the arrow scaled it. The scale is now measured from the arrow's own SVG instead of taken from the slide's, which also fixes arrows on a slide with a `zoom` frontmatter.

## 0.20.0

### Minor Changes

- [#433](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/433) [`14d78bc`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/14d78bc1eb4a612381b11a6b18f2b2ca1912ae8a) Thanks [@whitphx](https://github.com/whitphx)! - Add a line specifier to the endpoint shorthand, so an arrow snaps to a line of a code block without a hand-written `:nth-child()` selector. `to="[data-id=code]{3}"` takes the third line of the matched code block, `{3-5}` takes the box covering a range, and `{1,3-5}` takes several lines or ranges at once. Lines are counted from `1`, the same way Slidev's own line highlighting counts them, and a line specifier on its own, as in `to="{3}"`, takes the first code block on the slide. The long form of the same thing is the new `line1` and `line2` props.

## 0.19.0

### Minor Changes

- [#432](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/432) [`8e1bb1e`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/8e1bb1e48e316a7c02940c0c2ea3932ac9083cb7) Thanks [@whitphx](https://github.com/whitphx)! - Take `vue` and `@slidev/client` from the host deck as peer dependencies, requiring `vue` `^3.5.0` and `@slidev/client` `^51.0.0 || ^52.0.0`. The addon ships its components as source for the deck's own toolchain to compile, so both belong to the deck. `vue` was a direct dependency, so installing the addon pulled down a second copy of Vue that Slidev's bundler then aliased away, and `@slidev/client` was imported by the components without ever being declared. The `@slidev/client` peer is optional, since it already arrives with `@slidev/cli`, so there is nothing extra to install.

### Patch Changes

- [#430](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/430) [`1fc7e80`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/1fc7e80914e115b2a2036ae131aa9544cb7ce56f) Thanks [@whitphx](https://github.com/whitphx)! - Draw an arrow whenever it comes into view, including when the deck moves backward, as Slidev's own `v-click` content does. This undoes the 0.18.2 change that showed an arrow in its final state while the deck moved backward.

## 0.18.2

### Patch Changes

- [#418](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/418) [`d43b88a`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/d43b88a20dfb8de73b7269b2b00aef2bf753d956) Thanks [@whitphx](https://github.com/whitphx)! - Skip the drawing animation when the deck moves backward, so that an arrow coming back into view appears in its final state

## 0.18.1

### Patch Changes

- [#413](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/413) [`2b02bb2`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/2b02bb26192d16e2786c75149584ee73348d581d) Thanks [@whitphx](https://github.com/whitphx)! - Keep an arrow that has finished drawing from drawing itself again when it is re-rendered, as it is whenever its endpoints move

## 0.18.0

### Minor Changes

- [#395](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/395) [`40484cf`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/40484cf259474bf0564b0390273a66f963f5919b) Thanks [@whitphx](https://github.com/whitphx)! - Add a `line-style` prop accepting `solid` (the default), `dashed`, and `dotted`. The dash pattern scales with `width` and applies to the line only, leaving the arrow head solid, and dashed lines keep the stroke-drawing animation.

### Patch Changes

- [#402](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/402) [`d9fae18`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/d9fae18a49fd7f0b561cb9decc90550b6c646b01) Thanks [@whitphx](https://github.com/whitphx)! - Honor an explicit `0` for `head-size` and `roughness`. Both were read with a truthiness check, so a bound `:roughness="0"` fell back to the Rough.js default instead of drawing a straight line.

- [#404](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/404) [`66d769c`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/66d769cd901fe7d9996f7114d87eb564c778fb0a) Thanks [@whitphx](https://github.com/whitphx)! - Add tests covering the reactivity of the styling props in `useRoughArrow`.

- [#402](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/402) [`d9fae18`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/d9fae18a49fd7f0b561cb9decc90550b6c646b01) Thanks [@whitphx](https://github.com/whitphx)! - Regenerate the arrow when `width`, `arc`, `head-type`, `head-size`, `roughness`, `seed`, or `two-way` changes. These props were read once while the component was set up, so a bound value such as `:width="big ? 10 : 2"` kept rendering whatever it resolved to first.

## 0.17.0

### Minor Changes

- [#385](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/385) [`7c240b8`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/7c240b8f52ab6aac26d963101a9d282eba36fa9f) Thanks [@whitphx](https://github.com/whitphx)! - Accept plain CSS color values such as `var(--my-color)`, `#ff8800`, and `rgb(255 136 0)` in the `color` prop. Previously the prop only became a `text-*` UnoCSS class, which took effect only for the tokens UnoCSS happened to generate a utility for. UnoCSS tokens keep rendering exactly as before.

## 0.16.1

### Patch Changes

- [#366](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/366) [`ab59650`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/ab596501e5818dd841588cc65d017f00f1d4b000) Thanks [@whitphx](https://github.com/whitphx)! - Replace ESLint and Prettier with the Oxc toolchain (oxlint + oxfmt) for linting and formatting, and enable oxlint's type-aware rules. A few internal refactors were made to clear the new type-aware warnings (safer cast removals, a runtime instanceof check in splitPath, consistent early returns), none of which change runtime behavior.

## 0.16.0

### Minor Changes

- [#305](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/305) [`62b3be7`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/62b3be7360b858f2ef14b2f032acd057c6a863dd) Thanks [@whitphx](https://github.com/whitphx)! - Add shorter `duration` and `delay` props as alternatives to `animationDuration` and `animationDelay`. The original props are deprecated but still supported for backward compatibility.

## 0.15.1

### Patch Changes

- [#293](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/293) [`f6abc5e`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/f6abc5e9490b087e560175c6a0b4c9ace15ce990) Thanks [@whitphx](https://github.com/whitphx)! - Internal fix for reactivity of the animation state flag

## 0.15.0

### Minor Changes

- [#289](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/289) [`be2f4fb`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/be2f4fb22260135ed6b30277bad12e43bef931e9) Thanks [@whitphx](https://github.com/whitphx)! - Calculate the snapping position on the rect edge when not specified

### Patch Changes

- [#292](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/292) [`b6e5ed0`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/b6e5ed03a9e6ee61a6d370f560d6c12f5dcd1e89) Thanks [@whitphx](https://github.com/whitphx)! - Disable animation in print mode

## 0.14.0

### Minor Changes

- [#280](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/280) [`b102847`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/b1028475acdede4e3b45150498053a528ae2c979) Thanks [@whitphx](https://github.com/whitphx)! - Support "tail" and "head" named slots

## 0.13.13

### Patch Changes

- [#250](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/250) [`1671348`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/1671348569fa0cd45a0d50e13c9ab173cc8aaffe) Thanks [@whitphx](https://github.com/whitphx)! - Fix README.md about animation

## 0.13.12

### Patch Changes

- [#243](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/243) [`1efc18c`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/1efc18ce76ddd490d41ff44618db9e765cce1fc7) Thanks [@whitphx](https://github.com/whitphx)! - Fix to render arrows snapped to elements in the print mode

## 0.13.11

### Patch Changes

- [#219](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/219) [`ca207cf`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/ca207cf7ce69eb8460a81e143eda9ff2add485b4) Thanks [@whitphx](https://github.com/whitphx)! - Update README.md about setting the addon config

## 0.13.10

### Patch Changes

- [#216](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/216) [`41ffc1c`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/41ffc1c027be6bf41197ddbdb5478b1e5b9dc593) Thanks [@whitphx](https://github.com/whitphx)! - Remove test files from the NPM package

## 0.13.9

### Patch Changes

- [#214](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/214) [`bd6c5ea`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/bd6c5eaead277d94434df34ad033f4c87e5b6716) Thanks [@whitphx](https://github.com/whitphx)! - Stop element retrieval in inactive slides

## 0.13.8

### Patch Changes

- [#211](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/211) [`5a41195`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/5a411955d45c7355b1325050ea205d09a299fc78) Thanks [@whitphx](https://github.com/whitphx)! - Stop animation during slide transitions to avoid flickering

## 0.13.7

### Patch Changes

- [#197](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/197) [`6b75f0c`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/6b75f0c7abec185bb3d6f4c91351d7c2d21f3547) Thanks [@whitphx](https://github.com/whitphx)! - Fix the shorthand parser to ignore white spaces in the location part

## 0.13.6

### Patch Changes

- [`0aa24a7`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/0aa24a7cfd9bc2a4ba3ba90fc63c5cdade6f5e65) Thanks [@whitphx](https://github.com/whitphx)! - Fix NPM publishing workflow

## 0.13.5

### Patch Changes

- [`7ce80bf`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/7ce80bff7556230f7297aee260f6196c8e9e3443) Thanks [@whitphx](https://github.com/whitphx)! - Fix NPM trusted publishing workflow

## 0.13.4

### Patch Changes

- [`5e31bc5`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/5e31bc5152f272287554062a9fc28f3dead7da0e) Thanks [@whitphx](https://github.com/whitphx)! - Fix trusted publishing workflow

## 0.13.3

### Patch Changes

- [`ec03df7`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/ec03df74fb2df71e6699c860b80378ed3df5982f) Thanks [@whitphx](https://github.com/whitphx)! - NPM trusted publishing

## 0.13.2

### Patch Changes

- [#198](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/198) [`5b7202c`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/5b7202cda0f876eda61820e2c2d8bb09e5a6a116) Thanks [@whitphx](https://github.com/whitphx)! - Add MIT license

- [#201](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/201) [`369de80`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/369de806a07d51ae9bb39c44089bd86ec1d7abd1) Thanks [@whitphx](https://github.com/whitphx)! - Fix ESLint config

- [#200](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/200) [`b5232ba`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/b5232ba2aaf406e94d8da31e593434a72855238b) Thanks [@whitphx](https://github.com/whitphx)! - Set license in package.json

## 0.13.1

### Patch Changes

- [#185](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/185) [`8557f57`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/8557f5798998dcd64f18c54f85e52fba9eb7d9f3) Thanks [@whitphx](https://github.com/whitphx)! - Allow CSS selector including white spaces and special characters

## 0.13.0

### Minor Changes

- [#182](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/182) [`770bcfe`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/770bcfea8020c5b107b26edd0958798fa7bf7bcb) Thanks [@whitphx](https://github.com/whitphx)! - Animation is enabled by default and the `animated` prop is deleted. `static` prop is added instead to disable animation.

## 0.12.2

### Patch Changes

- [#167](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/167) [`8a295d2`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/8a295d29f50d79d963bec0f71b6008226d88c1f9) Thanks [@whitphx](https://github.com/whitphx)! - Animation works well with v-click

## 0.12.1

### Patch Changes

- [#164](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/164) [`83df5ac`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/83df5ac3d7bc181b60b1b8779e796d1a9f878c39) Thanks [@whitphx](https://github.com/whitphx)! - Animate overlay contents

## 0.12.0

### Minor Changes

- [#158](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/158) [`7bc1577`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/7bc15772169355e9ba7e5f972927cfd609d9963b) Thanks [@whitphx](https://github.com/whitphx)! - Arrow head positions and snapping points specified by absolute or percentage values

## 0.11.1

### Patch Changes

- [`ed982a7`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/ed982a75b6c6721c503643e146d1941ed05f448a) Thanks [@whitphx](https://github.com/whitphx)! - Fix stylesheet not to show unexpected shapes before the animation

## 0.11.0

### Minor Changes

- [#149](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/149) [`d08777a`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/d08777a0c2340b2069538c960e331658669f9483) Thanks [@whitphx](https://github.com/whitphx)! - Animation

## 0.10.2

### Patch Changes

- [#154](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/154) [`6e4bcfd`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/6e4bcfd126540dc33007394a194100e19c81b1a2) Thanks [@whitphx](https://github.com/whitphx)! - Fix arrow head implementation

- [#152](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/152) [`7de9227`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/7de92271cfb13afa333c6d6fa222e7c62b84f16d) Thanks [@whitphx](https://github.com/whitphx)! - Fix internal implementation of arrow head

## 0.10.1

### Patch Changes

- [#150](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/150) [`583880b`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/583880b06a4b21d9fce706c9a22e22b372b9a383) Thanks [@whitphx](https://github.com/whitphx)! - Fix internal implementation

## 0.10.0

### Minor Changes

- [#137](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/137) [`834fce2`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/834fce280729c32a5841775e923ee77865ffeeea) Thanks [@whitphx](https://github.com/whitphx)! - Auto-snap to prev/next element if no snap target or absolute position is specified

## 0.9.2

### Patch Changes

- [#135](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/135) [`023616e`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/023616e55b6b3359f5dfb60e09c60a27d783e5b8) Thanks [@whitphx](https://github.com/whitphx)! - Fix slides.md to set the 'at' props properly

- [#134](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/134) [`0836e65`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/0836e65764ef6cfb7f4f1c919122d9ffc8af96a8) Thanks [@whitphx](https://github.com/whitphx)! - Fix the props reactivity to work properly

## 0.9.1

### Patch Changes

- [#131](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/131) [`e1a4aa0`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/e1a4aa07413d2e2c9363f9acff40df6ce420d752) Thanks [@whitphx](https://github.com/whitphx)! - Refactoring: use the AbsolutePosition interface where reasonable

## 0.9.0

### Minor Changes

- [#129](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/129) [`44e03ba`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/44e03ba4cd4db6e5f728733b80ced91b74a593af) Thanks [@whitphx](https://github.com/whitphx)! - Add `from` and `to` shorthand

## 0.8.1

### Patch Changes

- [#127](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/127) [`a9568f4`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/a9568f42678d494a95fdbc6b97c47c7e0e50c3a3) Thanks [@whitphx](https://github.com/whitphx)! - Add provenance

## 0.8.0

### Minor Changes

- [#63](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/63) [`81edafd`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/81edafd10fad0d67f99e0453baade32e7c95c910) Thanks [@whitphx](https://github.com/whitphx)! - Accept any query selector to specify the anchor elements

### Patch Changes

- [#63](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/63) [`81edafd`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/81edafd10fad0d67f99e0453baade32e7c95c910) Thanks [@whitphx](https://github.com/whitphx)! - Fix flickering in page transitions

## 0.7.1

### Patch Changes

- [#64](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/64) [`e257dda`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/e257dda2bcb0bd02ce308850a3e6855e2b4e5f58) Thanks [@whitphx](https://github.com/whitphx)! - Query the anchor elements only inside the current page, which fixes a but in the presentation mode that snapped arrows are not rendered in the presenter preview

## 0.7.0

### Minor Changes

- [#48](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/48) [`787a5b4`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/787a5b49a18a3c789da97de1bc195b2b0e083142) Thanks [@whitphx](https://github.com/whitphx)! - Rename the arrowHeadType and arrowHeadSize options to headType and headSize

## 0.6.3

### Patch Changes

- [#43](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/43) [`b7d6c6c`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/b7d6c6c460db072c3c818b5f1dabbb2589385ca1) Thanks [@whitphx](https://github.com/whitphx)! - Delete invalid entry from the files field in package.json

## 0.6.2

### Patch Changes

- [#40](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/40) [`7fefd85`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/7fefd852c085719c879cf2d3bb5254d6c7876ae6) Thanks [@whitphx](https://github.com/whitphx)! - Fix to display the contents on straight arrows

## 0.6.1

### Patch Changes

- [#38](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/38) [`109c149`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/109c149a6d134a4147f29adbf338f38697181a5a) Thanks [@whitphx](https://github.com/whitphx)! - Resolve the problem in the build mode

## 0.6.0

### Minor Changes

- [#32](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/32) [`4986a65`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/4986a6537c6f3e9713d7eea8878b7e5b07db72c6) Thanks [@whitphx](https://github.com/whitphx)! - [BREAKING] Revert the previous version

## 0.5.0

### Minor Changes

- [#30](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/30) [`b4bcfaa`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/b4bcfaa0d67322dbd6aad6a8c75d5b48700102a7) Thanks [@whitphx](https://github.com/whitphx)! - [BREAKING] Reverse arc direction

## 0.4.0

### Minor Changes

- [#28](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/28) [`992d63c`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/992d63c8a65e1b64221da6f2154cab897df57bcd) Thanks [@whitphx](https://github.com/whitphx)! - Add a slot to be displayed at the midpoint of the arc

## 0.3.2

### Patch Changes

- [#25](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/25) [`c5e578d`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/c5e578d8632607ec49254e86bdd258d98730425b) Thanks [@whitphx](https://github.com/whitphx)! - Fix large arcs not to be drawn too rough

## 0.3.1

### Patch Changes

- [#22](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/22) [`2d80c44`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/2d80c440178a49322567f62fc45219b06062b228) Thanks [@whitphx](https://github.com/whitphx)! - Prevent the SVG element from covering the entire screen

- [#24](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/24) [`1bacd10`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/1bacd10af5888542e594c97eebd5b30747a6987c) Thanks [@whitphx](https://github.com/whitphx)! - Get the snapped element positions more precisely

## 0.3.0

### Minor Changes

- [#18](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/18) [`2e3cef5`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/2e3cef5ba0fa0f76e45d7f28979fe726242c9a00) Thanks [@whitphx](https://github.com/whitphx)! - Apply correct color palette

### Patch Changes

- [#14](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/14) [`bca9bf4`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/bca9bf42efead42417d7ae5304d3fd4445c4d69d) Thanks [@whitphx](https://github.com/whitphx)! - Polling to detect position/size changes on the snapped element

## 0.2.0

### Minor Changes

- [#8](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/8) [`f8a3adb`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/f8a3adb61f234b5c26a5b8e13e94a2bb31a43ff4) Thanks [@whitphx](https://github.com/whitphx)! - Add roughness and seed props

## 0.1.0

### Minor Changes

- [#6](https://github.com/whitphx/slidev-addon-fancy-arrow/pull/6) [`2662e30`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/2662e3000dd8f7036dc731ab9d99188a09068c7f) Thanks [@whitphx](https://github.com/whitphx)! - arrowHeadSize prop

## 0.0.3

### Patch Changes

- [`78a7be2`](https://github.com/whitphx/slidev-addon-fancy-arrow/commit/78a7be2a6ecb03022366c5f3431628448f39dfbc) Thanks [@whitphx](https://github.com/whitphx)! - Trigger release

## 0.0.2

### Patch Changes

- 33de7ac: Trigger release
