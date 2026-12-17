# Christmas Tree

一棵挂满 64 张手写祝福贺卡的 3D 装置艺术页。单文件 HTML，打开就是极光夜空、镜面湖与满树星光。

[![GitHub stars](https://img.shields.io/github/stars/zihao1125/christmas-tree?style=flat-square&labelColor=0b0b0d&color=e6cfa3)](https://github.com/zihao1125/christmas-tree/stargazers)
[![License](https://img.shields.io/badge/license-MIT-e6cfa3?style=flat-square&labelColor=0b0b0d)](LICENSE)

![Christmas Tree](docs/cover.jpg)

## 亮点

- **三段开幕**：蜡封贺卡启封 → 雾窗祝福（点任意处融雾入林）→ 挂满贺卡的星光树展开，全程可重播（R）。
- **64 张手写祝福贺卡**：16 套纸色 × 64 条不重样的冬日短句，每张卡面都由 Canvas 现场生成，再经流变着色器赋予独立的呼吸、挤压与回弹。
- **空间装置**：three.js 实时渲染极光夜空、黑曜镜湖、翡翠色松塔与满树玻璃彩球、暖金灯串，12 座炉边座椅环绕。
- **可玩**：下拉挤杆或点击按钮能再挤出一张新贺卡；多米诺音浪、星琴连线、篝火茶会与第一视角入座；射线拾取可直接点戳、拎起、拖拽贺卡。
- **贺卡工作台**：可手写一封火漆信（自定义收信人 / 寄语 / 落款）、展读全部心愿笺，也能挂载自己的画作，或一键导出典藏艺术海报。
- **雾窗手绘**：按 F 呼出哈气雾镜，指尖擦雾可写字画 ♡，按 B 哈气重雾，融雾即可入林。
- **配色坞与铭牌**：左侧 6 套色板实时换装，左下角镌刻当前釉色与摆动幅度，可一键自动轮转。
- **中英切换**：右上角 EN / 中 一键切换，铭牌、提示、贺卡文案整站跟随。
- **可选手势**：接 MediaPipe Hands 用摄像头张掌 / 握拳控制（需 HTTPS 或 localhost）。

## 从抖音来的朋友

- 直接用电脑浏览器打开 **https://zihao1125.github.io/christmas-tree/**（或本地打开 `index.html`）就能玩，不用注册、不装任何东西。
- 开场先点蜡封上的「轻启」，看到「Merry Christmas」那一屏后点任意处融雾入林，才进入主场景。
- 拖动画面转视角，滚轮缩放，点卡片会轻轻回弹，按住可以拎起来；下拉挤杆还能再挤出一张新贺卡。
- 手机端 3D 负载较重，建议用电脑看全效果。
- 喜欢的话，点一下右上角的猫头图标（GitHub Star），或仓库右上角的 **Star**——这棵树能不能长到更多人的时间线里，就靠这一下。

如果它让你多停了两秒，欢迎顺手 [点个 Star](https://github.com/zihao1125/christmas-tree/stargazers)。

## 运行

```bash
python3 -m http.server 8080   # 打开 http://localhost:8080
```

首次加载需联网取 three.js 与 MediaPipe 两个 CDN 资源。

## 技术

three.js r128 · Canvas 2D 卡面绘制 · 自定义 GLSL · Web Audio · MediaPipe Hands

## 致谢

这个项目在抖音被许多博主自发录屏、讲解、转发，才从一个人的深夜练习变成这么多人看到的一棵树。谢谢每一位愿意花几十秒把它拍下来、配上一句「这也太好看了」的人——你们的自来水，比任何投放都管用。

也谢谢每一个点进来、读了树上某张贺卡、又把链接丢给朋友的人。

如果你在抖音、小红书或 B 站发过相关内容，欢迎开个 Issue 留下链接，我会把致谢名单补到这里。

## License

MIT
