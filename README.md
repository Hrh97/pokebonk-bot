# PokéBonk 自动辅助（YG 维护版）

PokéBonk 电脑版的挂机刷局辅助：自动走位、收集、抓宝可梦、裂隙自动化、赌场梭哈、开局结束自动下一局。

> **本仓库是 fork 深改版**，不是原版。上游与相关项目见下方「上游与致谢」。

---

## 上游与致谢（Absorbed Upstreams）

本仓库在以下开源项目的基础上修改而来，感谢原作者：

| 项目 | 关系 | 吸收了什么 |
| --- | --- | --- |
| [geekRoy0126/pokebonk-bot](https://github.com/geekRoy0126/pokebonk-bot) | **直接上游**（本仓库 git 历史的起点） | 页面注入架构（launcher.mjs 条件断点注入）、走位/收集/弹窗处理框架、start.bat 一键启动、README 使用说明骨架。原版停在 11 月下旬版本。 |
| [Ikaros-521/pokebonk-afk](https://github.com/Ikaros-521/pokebonk-afk) | 参考实现（未直接引入代码） | 后台挂机思路（伪装 document.hidden、Web Worker 保活 rAF）。本仓库走「桌面客户端注入」路线，不需要 Tampermonkey。 |

其余调研过但未吸收的项目：Insomnia-7/pokebonk-afk-helper（0.10 后断连）、pkeios/PokebonkBotardo（Playwright 代打）、YileinaPiFa/PokeBonkModifier（作弊修改器）。

## 本仓库新增 / 修改（相对上游）

- **0.11.5 裂隙两段式**（2026-12-05，build mx9dj4qd 源码实证）：`use()` 开撕裂口 entrance（30 秒寿命）→ 走近 2.6m 按 E → 弃牌卡自动选词缀 → 当场开场。旧版「直接开场」机制已失效。
- **赌场最大赌博**（2026-12-05）：Casino Rocket 的 Máximo 红钮两段确认梭哈 → ×N 连拉 → 单次兜底。
- **圣地弹窗修复**（2026-12-04）：`showLeaveSanctuary` / `showSanctuaryPath` 卡片顺序相反的区分处理，绝不进加时赛。
- **boss 在场强制目标**（2026-12-02）：0.10.51+ 的 `run.endless/relay` 对象化导致 boss 不推进的补偿。
- **boss 召唤窗口裂隙让位**（2026-12-04）：收益 453 → 1334 沙/局。
- 观测模式、极巨化自动释放、投球混淆名 `$303d3r` 适配等，详见 git log。

---

## 网页版玩家（Tampermonkey / 油猴）

不玩桌面客户端、只在浏览器里玩 pokebonk.com？装 [Tampermonkey](https://www.tampermonkey.net/) 扩展后一键安装油猴版：

**[点这里安装 pokebonk-afk 2.7.0](https://raw.githubusercontent.com/Hrh97/pokebonk-bot/main/web-userscript/pokebonk-afk.user.js)**（Tampermonkey 会自动弹出安装页）

油猴版功能：阻止切屏暂停、后台持续运行、自动 WASD 绕圈打怪、弹窗自动处理、封印挑战自动选；**F8 启停、F9 显隐面板**。v2.6.4 起 F8 停止后会自动恢复游戏音乐（修复后台停止后音频管线被 Chromium 挂起导致音乐不回的问题）。

**v2.7.0 全整合版（2026-12-07）**：新增**主菜单自动开局**——断线重连/刷新后停在选人界面或主菜单时，自动按 开始游戏→经典模式→选初始宝可梦→出发 进局，不再需要手动点（面板「弹窗与自动化 → 主菜单自动开局」可关）。这一版把桌面注入线（bot.js + launcher）的日常能力整合进单一油猴脚本，装这一个就够，不用再跑 ego/CDP/driver。深度决策（精确稀有度数值、逐帧危险度）仍以桌面注入线为准，但日常刷局/委托/星尘油猴版已全覆盖。

以后升级：Tampermonkey 会自动检测 raw 链接的新版本提示更新，或手动点上面的链接重装。

---

## 一、下载

1. 打开右边的 **Releases**，下载最新的 **`bot.zip`**
   （或者点绿色的 **Code → Download ZIP**）。
2. **先别解压！** 右键 zip → **属性** → 底部勾选 **「解除锁定」** → 确定。
   不做这一步，Windows 可能弹出「智能应用控制已阻止…」。
3. 把 zip 解压到任意文件夹。

## 二、运行

1. 如果 PokéBonk 已经开着，**先完全关掉**。
2. 双击 **`start.bat`**。
3. 第一次运行会：
   - **检查 Node.js**：没装的话会问 `Install Node.js LTS automatically now [Y,N]?`，按 **Y** 自动安装。
   - **自动找游戏**：找不到时，把 `PokeBonk.exe`（或游戏文件夹）**拖进黑色窗口**，按回车。找到后会记住，下次直接打开。
4. 游戏自动启动，右上角出现 **「PokéBonk 辅助」** 面板，就成功了。

> 黑色窗口**不要关**，关了辅助就停了。

## 三、怎么用

开一局离线游戏，辅助会自动开始。面板上每一项都能勾选开关，设置会自动保存。

| 快捷键 | 作用 |
| --- | --- |
| F6 | 自动跳跃 开/关 |
| F7 | 折叠面板 |
| F8 | 自动走位 开/关 |
| F9 | 自动选升级卡 开/关 |
| F10 | 结束后自动下一局 开/关 |

## 四、常见问题

**「'node' 不是内部或外部命令」**
用新版的 `start.bat`，它会自动安装 Node.js。也可以自己到 <https://nodejs.org> 装 LTS 版本。

**「智能应用控制已阻止可能不安全的文件」**
回到第一步：右键 zip → 属性 → 解除锁定，再重新解压。
或者在文件夹地址栏输入 `cmd` 回车，运行 `node launcher.mjs`。

**被杀毒软件拦截**
辅助通过调试端口控制游戏，有些杀毒软件会误报。把辅助所在的文件夹加入杀毒软件的信任 / 排除列表即可。

**连不上游戏页面**
先把 PokéBonk 完全关掉（包括任务管理器里的残留进程），再双击 `start.bat`。

**游戏换了位置**
不用管，会自动重新查找。也可以删掉文件夹里的 `game-path.txt` 强制重新查找。

**面板显示「已暂停」**
当前是排名局 / 合作局 / 对战局，辅助不会运行。换成离线局即可。

**裂隙开了口却不去打**
裂隙口只有 30 秒寿命。确认面板「裂隙自动化」开着；离口太远（>22 米）会放弃导航等下一轮自动重开，属正常。

---

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `start.bat` | 双击这个启动 |
| `launcher.mjs` | 启动器：找游戏、带调试端口启动、注入辅助 |
| `bot.js` | 辅助本体（走位、选卡、面板） |
| `game-path.txt` | 自动生成，记住游戏位置 |

辅助不修改任何游戏文件，关掉黑色窗口、重启游戏就完全恢复原样。

---

## 部署（从源码跑 / 二次开发）

```bash
git clone https://github.com/Hrh97/pokebonk-bot.git
cd pokebonk-bot
# 唯一依赖：Node.js ≥ 18（start.bat 会自动装）
node launcher.mjs        # 或直接双击 start.bat
```

- `bot.js` 是纯前端脚本，无 npm 依赖；改完直接重启 `start.bat` 生效。
- 游戏版本升级后如行为异常：游戏 main bundle 会随版本换混淆名，看 git log 里「0.11.5 build mx9dj4qd 源码实证」注释段落定位需要适配的混淆符号。
- 本仓库不追逐排名局；只在离线/单人局运行，检测到排名局自动暂停（内置，不可关闭）。
