# Super Mario Bros. — World 1-1 (HTML5 单文件复刻)

一个**单 HTML 文件**的《超级马里奥兄弟》World 1-1 网页复刻版：零外部依赖、零构建步骤、打开即玩，电脑键盘和手机触屏都能跑。

> 在线试玩：https://bcsacrr.github.io/super-mario-html5/
>
> 姊妹版（同一套逻辑与关卡，主角换成“苗儿”）：https://bcsacrr.github.io/super-miaoer/

## 特性

- **画面**：使用原版 NES 精灵图（内嵌 base64，无外部请求），完整 256×240 像素分辨率、`image-rendering: pixelated` 锐利缩放；还原 1-1 全部地形：问号砖、砖块、管道、阶梯、旗杆、城堡、云、山、灌木。
- **声音**：WebAudio 实时合成 NES 风格声音（12.5%/25%/50% 脉冲波 + 三角波 + 噪声通道）——地上主题曲（含加速版）、死亡 / Game Over / 通关小号，以及跳跃、金币、踩敌、顶砖、破砖、蘑菇、火球、踢壳、1UP、旗杆等全部音效。**没有任何音频文件**，整包只有 78 KB。
- **玩法**（忠实原版 1-1）：
  - 小马里奥 / 超级马里奥 / 火力马里奥（蘑菇 → 火花；火力可发射火球，最多 2 颗）
  - 板栗仔（踩踏、连续踩踏 100→200→400→…→8000→1UP）
  - 绿乌龟：踩一下变壳，踢壳（连撞得分）、踩壳停壳、壳过一会儿会苏醒
  - 多金币砖、星星砖（无敌 + 调色板闪烁）、隐藏 1UP 砖、普通问号砖
  - 时间 400 倒计时（≤100 音乐加速）、旗杆按高度计分（100/400/800/2000/5000）、进城堡、时间奖励（×50）、烟花彩蛋、最高分本地保存
  - 生命 3 条、死亡重生、GAME OVER、COURSE CLEAR 结算
- **操作手感**：与原版一致的加减速、急停（skid）、可变跳跃高度、按住跳更高、贴墙滑跳、蹲下（大马里奥）、只能向右卷轴。
- **移动端**：触屏自动显示虚拟按键（◀ ▶ ▼ + B 跑/火球 + A 跳），支持多点触控；横竖屏自适应；右上角有静音 / 暂停 / 全屏按钮；切到后台自动暂停、切回自动恢复。
- **性能**：固定 60Hz 时间步长 + requestAnimationFrame 渲染；单文件 78 KB，加载 < 0.4s，无需网络资源。

## 操作

| 动作 | 键盘 | 触屏 |
| --- | --- | --- |
| 移动 | ← → / A D | ◀ ▶ |
| 跳 | Z / 空格 / ↑ / W / K | A |
| 跑 / 火球 | X / Shift / J / B | B（跑·火） |
| 蹲下（大马里奥） | ↓ / S | ▼ |
| 开始 / 确认 | Enter 或 任意跳跃键 | 点画面或 A |
| 暂停 | P / Esc | 右上角 ❚❚ |
| 静音 | M | 右上角 ♪ |
| 全屏 | — | 右上角 ⛶ |

## 运行

直接双击 `index.html` 即可（Chrome / Edge / Safari / Firefox 均可）。
如果想用本地服务器：

```bash
python -m http.server 8000
# 打开 http://127.0.0.1:8000/index.html
```

> 提示：浏览器要求先有一次用户操作（按键 / 触屏）才能发声，按 Enter 或点一下屏幕进入游戏后音乐就会响起。

## 实现说明

- 全部代码在 `index.html` 内：Canvas 2D 渲染、手写瓦片碰撞与实体系统、固定步长游戏循环、WebAudio 合成器、触屏输入。
- 关卡数据为 212×15 的字符地图；问号砖内容、敌人出生点、隐藏砖等以少量数据表驱动。
- 精灵帧与调色板变体（火力马里奥、无敌闪烁）在启动时预渲染到离屏 canvas，运行期只有 `drawImage`，保证低端手机也流畅。
- 源代码中的注释与结构尽量保持简洁，便于继续扩展其它关卡。

## 素材与灵感来源

- 精灵图 / 瓦片图 / 位图字体与 1-1 关卡布局数据：参考 [meth-meth-method/super-mario](https://github.com/meth-meth-method/super-mario)（"Code Super Mario in JS" 系列）。
- 单文件结构、主题曲音符转录与音效设计参考：[INONONO66/fable-5.1-mario](https://github.com/INONONO66/fable-5.1-mario)。
- 其它灵感：[robertkleffner/mariohtml5](https://github.com/robertkleffner/mariohtml5)、[reruns/mario](https://github.com/reruns/mario)、[FullScreenMario](https://github.com/umaim/Mario)。

## 声明

本项目为个人学习 / 同人非商业作品。《Super Mario Bros.》及其角色、音乐、图像版权归 Nintendo 所有。请勿用于商业用途；如有侵权请联系删除。
