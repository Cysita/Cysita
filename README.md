<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Cysita/Cysita/main/assets/rally-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Cysita/Cysita/main/assets/rally-light.svg">
  <img width="100%" src="https://raw.githubusercontent.com/Cysita/Cysita/main/assets/rally-light.svg" alt="Cysita — a pointer traces a path from a court to overlapping orange and green dots.">
</picture>

I like turning edge cases into tools you can try in a browser. · [简体中文](https://github.com/Cysita/Cysita/blob/main/README.zh-CN.md)

### [Fixture Rescue](https://github.com/Cysita/fixture-rescue)

A court floods just before play starts. Once you reschedule, which teams and referees need to know?<br>
[Try the 3-minute drill](https://cysita.github.io/fixture-rescue/#pilot-en) · [中文演练](https://cysita.github.io/fixture-rescue/#pilot)

### [Scatter Veil](https://github.com/Cysita/scatter-veil)

Half of the 720 rows are orange. Why do you see only blue, even when you reverse the draw order?<br>
[Open the scatterplot](https://cysita.github.io/scatter-veil/#demo=hidden-orange) and choose **Reveal orange**.

### [Hoverpaths](https://github.com/Cysita/hoverpaths)

The pointer reaches the right menu item. So why did the page throw an error?<br>
[Replay the path](https://cysita.github.io/hoverpaths/errors.html#stale-diagonal) · **Playwright test** → **Download .spec.mjs** · [Run it locally](https://github.com/Cysita/hoverpaths#catch-errors-on-a-successful-path)

> I track errors separately because of [this TDesign dropdown](https://github.com/Tencent/tdesign-vue-next/pull/7206#issuecomment-8113326353). It selected the right item and closed, but mouse-down threw an exception and cleanup logged an error.

Also in the browser · [Check headline overlap](https://cysita.github.io/hero-wrapcheck/) · [Make a remote control cover](https://cysita.github.io/remote-cutout/) · [Compare citation styles](https://cysita.github.io/csl-locale-check/)
