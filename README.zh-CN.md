<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Cysita/Cysita/main/assets/rally-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Cysita/Cysita/main/assets/rally-light.svg">
  <img width="100%" src="https://raw.githubusercontent.com/Cysita/Cysita/main/assets/rally-light.svg" alt="Cysita，鼠标轨迹从球场划向一组相互遮挡的橙色和绿色圆点。">
</picture>

我喜欢把不容易说清的问题，做成能动手试的例子。 · [English](https://github.com/Cysita/Cysita/blob/main/README.md)

### [赛程应变台](https://github.com/Cysita/fixture-rescue)

赛表已经发出，一片场地突然积水。五场比赛里有一场不能动。改排后，得通知哪些队伍和裁判？<br>
[试一次 3 分钟封场演练](https://cysita.github.io/fixture-rescue/#pilot) · [English drill](https://cysita.github.io/fixture-rescue/#pilot-en)

### [Scatter Veil](https://github.com/Cysita/scatter-veil)

720 条记录里有一半是橙色的，为什么正着画、倒着画都只看见蓝点？<br>
[打开散点图](https://cysita.github.io/scatter-veil/#demo=hidden-orange)，点一下 **Reveal orange**。

### [Hoverpaths](https://github.com/Cysita/hoverpaths)

鼠标明明移到了正确的菜单项，页面怎么还报错了？<br>
[回放这条轨迹](https://cysita.github.io/hoverpaths/errors.html#stale-diagonal) · **Playwright test** → **Download .spec.mjs** · [在本地复跑](https://github.com/Cysita/hoverpaths/blob/main/README.zh-CN.md#到达了目标途中有没有报错)

> 我把报错单独记下来，起因是 [TDesign 的这个下拉菜单](https://github.com/Tencent/tdesign-vue-next/pull/7206#issuecomment-8113326353)。选项点对了，菜单也关了，可按下鼠标时抛了一次异常，清理时控制台又报了一次错。

还可以试试 · [检查标题遮挡](https://cysita.github.io/hero-wrapcheck/) · [做一张遥控器纸罩](https://cysita.github.io/remote-cutout/) · [对照引文样式](https://cysita.github.io/csl-locale-check/)
