---
name: ui-library-picker
description: "Pick and install the right UI, animation or chart library, such as React Bits, Watermelon UI, Kokonut UI, Apache ECharts or Anime.js. Use for 'which component library', 'add a chart' or a plain-looking site."
---

# UI library picker

Good free components exist for almost everything, so building a tilting card or a chart by hand is rarely worth it. The risk is the opposite one: five libraries, three animation engines and a page that looks like a catalogue. This skill picks the fewest pieces that do the job, checks they may be used, and makes them look like they belong.

## Workflow

1. **Read the project.** Framework, styling (Tailwind or not, and which version), what is already installed, and the design tokens. An installed library that can do the job wins.
2. **Name the need in one line.** "A chart of sales by month", not "make it nicer". If the need is only polish, no library will fix it.
3. **Check the browser first.** Dialogs, dropdowns, date fields, sideways carousels and simple fades often need no library.
4. **Pick one source per need** from the table, and check its current docs. These projects change quickly: install commands, versions and licences below were checked in December 2026.
5. **Check the licence** before copying.
6. **Install, restyle, measure, test,** then report.

## What to use for what

| Need | Start with | Works with | Licence |
|---|---|---|---|
| Showpiece effects: animated text, tilting cards, 3D galleries, moving backgrounds | [React Bits](https://reactbits.dev) | React, with or without Tailwind. Vue version: [Vue Bits](https://vue-bits.dev) | MIT with Commons Clause |
| Landing page sections and page layouts | [Watermelon UI](https://ui.watermelon.sh) | React and Tailwind | Described as open source. Confirm the terms on its site |
| Cards, buttons, inputs, AI chat parts | [Kokonut UI](https://kokonutui.com) | React, Tailwind, shadcn/ui, Motion | MIT. A paid Pro set exists too |
| Charts of any kind | [Apache ECharts](https://echarts.apache.org) | Any framework, or none | Apache 2.0 |
| Custom animation, SVG drawing, timelines | [Anime.js](https://animejs.com) | Any framework, or none | MIT |

**Not React?** The first three do not fit. Use ECharts and Anime.js, look for a port, or write the effect in CSS. Never add React to a site for one card.

**Limits.** One source of components, one animation engine and one chart library per project. At most one showpiece effect per page. If the project already uses Motion or GSAP, do not add Anime.js.

## Licences, in plain words

- **MIT and Apache 2.0:** free to use in commercial work. Keep the licence notice with the code.
- **MIT with Commons Clause (React Bits):** fine inside a website or product, including paid client work. Not fine to sell the components themselves, for example in a template pack or a component library. If the user is building something like that, choose another source.
- **Free and paid tiers:** copy only from the free part. Never copy code from a paid block without a licence.
- **Copied code belongs to the project.** It gets no updates, so note the source and date in a comment.

This is a summary and not legal advice. Read the licence file when money depends on it.

## Installing

Copying components usually goes through the shadcn command. It writes source files into the project, so commit first and read the diff after.

```bash
npx shadcn@latest add @react-bits/BlurText-TS-TW   # name, language, styling
```

Take the exact command from the component's own page. Look at what it adds: an extra animation or 3D package can be many times larger than the component.

### Anime.js

Version 5 is current. Many examples, and much generated code, still use version 3, which does not run on it.

```js
// Version 3, no longer works: anime({ targets: '.card', translateY: 20, easing: 'easeOutQuad' })
import { animate, stagger } from 'animejs';

if (!matchMedia('(prefers-reduced-motion: reduce)').matches) {
  animate('.card', { opacity: [0, 1], y: [20, 0], duration: 400, delay: stagger(60), ease: 'outQuad' });
}
```

For simple moves import `waapi` instead and call `waapi.animate(...)`. It uses the browser's own engine. In a test bundle it came to about 5 KB compressed, against 20 KB for `animate`, `stagger` and `createTimeline`. In React, start animations in an effect and clean them up with `createScope(...).revert()`.

### Apache ECharts

Import only the parts in use. In a test bundle, one bar chart came to about 179 KB compressed, against 383 KB for everything, so also load it only when the chart is near the screen.

```js
import * as echarts from 'echarts/core';
import { BarChart } from 'echarts/charts';
import { GridComponent, TooltipComponent, AriaComponent } from 'echarts/components';
import { SVGRenderer } from 'echarts/renderers';
echarts.use([BarChart, GridComponent, TooltipComponent, AriaComponent, SVGRenderer]);

export function salesChart(el, months, sales) {
  const css = getComputedStyle(el);
  const chart = echarts.init(el, null, { renderer: 'svg' });
  chart.setOption({
    aria: { enabled: true },
    animation: !matchMedia('(prefers-reduced-motion: reduce)').matches,
    color: [css.getPropertyValue('--accent').trim() || '#2563eb'],
    textStyle: { fontFamily: css.fontFamily },
    tooltip: { trigger: 'axis' },
    xAxis: { type: 'category', data: months },
    yAxis: { type: 'value' },
    series: [{ type: 'bar', name: 'Sales', data: sales }],
  });
  const resize = new ResizeObserver(() => chart.resize());
  resize.observe(el);
  return () => { resize.disconnect(); chart.dispose(); };
}
```

- The container needs a height, or the chart is invisible.
- The screen reader description is off until `AriaComponent` is registered and `aria.enabled` is set. Offer the numbers as a table too.
- Pick the chart from the question: bars to compare, a line for change over time. Having every chart type is not a reason to use an unusual one.

For two or three bars, plain HTML and CSS is lighter than any chart library.

## Make it belong

A copied component is a starting point. Before it counts as done:

1. **Swap its colours, fonts, radius and shadows** for the project's tokens. Purple gradients and glows are the default look of these libraries, and the quickest giveaway.
2. **Replace all sample text,** names, avatars and numbers. Never ship an invented review or statistic.
3. **Test it** with the keyboard, on touch, with reduced motion, and at 320 px. Many showpiece effects are made for a mouse on a wide screen.
4. **Delete what is unused:** extra variants, props and packages.
5. **Measure.** Compare the page size before and after. If one effect adds more than about 50 KB compressed, load it late or find a lighter one.

## Report

- **Picked:** each library or component, for what, and why this one
- **Rejected:** the closest alternative, and why not
- **Licence and source** of each copied piece
- **Cost:** size added, measured
- **Not verified:** anything not run or not tried on a phone
