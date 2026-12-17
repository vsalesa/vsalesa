# OpenAI Apps SDK UI — design system extraction (temporary home)

> Temporary: this folder lives in the profile repository only until
> Victor creates a separate repository for it. It will move there.

Extraction of OpenAI's official design system, measured from the
source on 2026-12-17, for general use: chat cards, flow and
architecture diagrams, selectors, charts and PNG renders with the
exact ChatGPT look and feel, for any project.

Source: https://github.com/openai/apps-sdk-ui — package
`@openai/apps-sdk-ui` v0.2.2, MIT © OpenAI, React 18/19 + Tailwind 4.
Values and inventory reproduced under MIT with this notice. Icon SVGs
are embedded in `preview-iconos.html` under MIT with its notice;
component code is not copied: import it from the package or reproduce
it with the recipes in DESIGN_SYSTEM.md §9.

## What's here

- `DESIGN_SYSTEM.md` — exact tokens, inventory of the 29 components
  with variants/states and of the 755 icons with format and sizes,
  how each component is built in React, and recipes for what the
  package does not ship (Card, Carousel, Chat, diagrams/charts).
- `tokens.json` — the 723 variables measured from the source CSS,
  plus components and icons with their viewBox.
- `theme.css` — the variables under their original names, ready to
  map: scope a container with `data-theme="light"` or
  `data-theme="dark"`. The source PostCSS helpers (`alpha()`,
  `spacing()`) are converted to `color-mix()` and `calc()` so it
  works without their build.
- `catalogo.html` — one big self-contained visual catalogue with
  every template and option: cards, diagrams, selectors, charts,
  the 29 components, an icon sample and the tokens, with a global
  light/dark switch.
- `preview.html` — the 29 components with variants, sizes and
  states, plus the Card/Carousel/Chat/diagram compositions, light
  and dark, self-contained.
- `preview-iconos.html` — searchable contact sheet with all 755 real
  icons embedded (MIT © OpenAI, notice in the file).
- `templates/` — the official reservation card as reference, the
  diagram-card template, and self-contained SVG templates (flow,
  architecture, layered architecture, selectors, bar chart; light
  and dark) to render as PNG.

## Not included: the rendered PNG examples

The example PNGs (flow, architecture, layered architecture,
selectors and bar chart, light and dark, rendered at 3×) are binary
and are not uploaded here. They regenerate from the SVG templates
in `templates/` with the procedure below.

## How to use it

1. **In a React app**: install `@openai/apps-sdk-ui`, import
   `@openai/apps-sdk-ui/css` and the components/icons by name
   (DESIGN_SYSTEM.md §9). This is the exact route.
2. **Without React / anywhere**: map the `theme.css` variables
   one-to-one, scoping a container with `data-theme="light|dark"`;
   no loose hex values outside the tokens.
3. **Diagrams and charts as PNG**: start from the SVG templates,
   edit nodes/labels/data and render at high resolution (below).
4. Check light and dark against `preview.html` and
   `preview-iconos.html`.

## Render a diagram to PNG

The templates are self-contained SVG. With CairoSVG in a venv:

```bash
python3 -m venv /tmp/svgvenv && /tmp/svgvenv/bin/pip install cairosvg
/tmp/svgvenv/bin/python -c "import cairosvg; cairosvg.svg2png(
  url='templates/diagrama-flujo-claro.svg',
  write_to='diagrama-flujo-claro.png', scale=3)"
```

`scale=3` gives three times the viewBox. Equivalent alternatives:
`rsvg-convert -z 3`, Inkscape `--export-png`, or a headless HTML
capture with `--force-device-scale-factor=3`.

## Licence

MIT © OpenAI. Use, copy and modification are permitted keeping the
copyright and licence notice. This extraction keeps them here and in
`theme.css`.
