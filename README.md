# daily-mini-sites

个人日常小网站合集 · Little everyday web projects.

每个项目一个文件夹，纯 HTML，通过 GitHub Pages 访问：`https://anqitan.github.io/daily-mini-sites/<文件夹名>/`

| 项目 | 说明 |
|---|---|
| [`baby-reveal/`](baby-reveal/) | 性别揭晓盲挖蛋糕：大家用各自手机联网一起挖，只有宝宝真实性别的颜色能连成线，挖到最后才揭晓。 |

## baby-reveal 怎么用

1. 打开 `https://anqitan.github.io/daily-mini-sites/baby-reveal/`，由知道答案的人选性别、棋盘（3×3 / 5×5）和参与的人。
2. 点「藏好颜色，生成联网房间」，把弹出的链接发给大家。答案加密在链接里，看不出来。
3. 每个人打开链接，选自己是谁，轮流挖。颜色在挖开的那一刻才决定：另一种颜色永远连不成线；3×3 一定是最后一颗才连上，5×5 尽量在最后几颗。金色彩蛋不算颜色，用来把悬念留到最后。

实时同步用的是免费的公共 MQTT 服务器 [EMQX](https://www.emqx.com/en/mqtt/public-mqtt5-broker)（每个房间一个随机频道，只传「挖了哪一颗、什么颜色」）。
