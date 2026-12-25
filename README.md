# 像素小人接驳 · 纯净版 / Pixel Commuter Shuttle

**V1.9.26.12.25.13.01**

单文件离线 HTML5 休闲益智小游戏。纯前端实现，无外部资源依赖、无账号体系、无广告或内购、无数据采集，浏览器直接打开 `index.html` 即可游玩。

A self-contained, single-file HTML5 puzzle game built with vanilla JavaScript, CSS, SVG and WebAudio. Runs offline by opening `index.html` in any modern browser. No external assets, no accounts, no ads, no in-app purchases, no tracking.

---

## 玩法 / How to Play

- 上方彩色方块为等待上车的小人；只有四向无遮挡、能沿空格走廊走到出口的小人才能走出并上车。
- 下方候车区为 3 行 × 5 列，每列最上面一辆小巴可点击进入停车位；车辆前移与补位均带行驶轨迹动画。
- 车顶数字表示剩余空位；小人上车后数字递减，满载后小巴带驶离动画离开。
- 相邻两列的小巴可通过腰部连线绑定（可同色或异色、可跨行、间隔不超过 3 辆），须同时到列首并同时停入车位，装满后同时驶离。
- 每关等待小人的逐色人数与全部车辆空位数严格配平；车位无匹配颜色时保留等待，车位堵死即本局失败。
- 提供手动「+1 车位」「整理车位」「重排车流」「提示」及音乐/音效独立开关，无自动救援。

- Colored tiles represent waiting passengers. A passenger can leave only when an unobstructed four-directional corridor reaches the exit.
- The staging area is 3 rows × 5 columns; the top bus of each column can be parked. Advancing and refilling buses use smooth driving animations.
- The number on the bus roof shows remaining seats and decreases as passengers board; full buses drive away.
- Buses in adjacent columns can be linked at the waist (same or different colors, across rows, up to 3 cars apart). Linked buses park together and depart together when both are full.
- Each level balances passenger counts by color against total bus seats. A bus with no matching passenger waits; blocked parking means the round is lost.
- Manual controls include +1 parking slot, tidy slots, reshuffle, hint, and independent music/SFX toggles. No automatic rescue.

## 技术 / Tech

单文件 HTML / CSS / JavaScript；矢量小巴 SVG；WebAudio 合成背景音乐与音效；零第三方库、零网络请求。

Single HTML/CSS/JavaScript file; SVG bus artwork; WebAudio-synthesized music and SFX; zero third-party libraries, zero network requests.

## 版权 / Copyright

© 2026 AndyWang. All rights reserved.

本作品为个人展示与学习用途，未附加开源许可证。未经作者书面许可，不得用于商业用途或再分发。
Personal showcase and learning purpose. No open-source license is granted. No commercial use or redistribution without the author's written permission.
