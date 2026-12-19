<h1 align="center">WickedMeter</h1>

<p align="center">
  <strong>《恶意不息》联机伤害统计</strong><br>
  No Rest for the Wicked · Co-op Damage Meter<br>
  <sub>Windows x64　·　v0.3 实验版　·　非官方 Mod</sub>
</p>

<p align="center">
  <a href="https://github.com/Co1dog/WickedMeter/releases/download/v0.3/WickedMeter-0.3-Setup.zip"><strong>下载安装版</strong></a>
 　·　
  <a href="https://github.com/Co1dog/WickedMeter/releases/download/v0.3/WickedMeter-0.3.zip">下载手动版</a>
 　·　
  <a href="https://github.com/Co1dog/WickedMeter/releases/tag/v0.3">版本说明</a>
</p>

## 刚才那一刀，砍的是 Boss 还是队友？

WickedMeter 把小队战报放在游戏右上角。谁打出了最高伤害，谁扛住了最多伤害，谁一刀劈到了自己人，打完抬眼就知道。

<p align="center">
  <img src="preview.png" width="518" alt="四人小队战报示例，展示团队 DPS、个人对敌伤害、承受伤害、友伤和分色输出曲线"><br>
  <sub>四人面板预览 · 模拟数据</sub>
</p>

看看图里的 **Raven**。这场打出了 **11,439** 点对敌伤害，还送了队友 **136** 点友伤。两笔账分开算，砍到自己人可刷不了 DPS。

- **看配装**　换把武器，按 <kbd>F9</kbd> 清零再打一轮。按对敌伤害排序的彩条，能让你一眼看出和队内第一的差距。
- **看爆发**　按 <kbd>F10</kbd> 切换最近 30 秒的 DPS 曲线。顺着角色对应的颜色，看看队友的爆发有没有撞在一起。
- **看承伤**　输出之外，谁顶在前面吃了多少伤害也有记录。想专心躲招，按 <kbd>F8</kbd> 收起面板，统计照常进行。

## 装好，拉上队友，开打

先退出游戏，**下面两种方式任选一种**。如果游戏目录已有 `winhttp.dll`，请勿覆盖。汉化使用的 `version.dll` 可以保留。

| 下载 | 安装方式 |
| --- | --- |
| **[安装版 · 推荐](https://github.com/Co1dog/WickedMeter/releases/download/v0.3/WickedMeter-0.3-Setup.zip)** | 解压后运行 `WickedMeter-0.3-Setup.exe`，确认游戏目录或手动选中 `NoRestForTheWicked.exe`。 |
| [手动版](https://github.com/Co1dog/WickedMeter/releases/download/v0.3/WickedMeter-0.3.zip) | 解压后把 `winhttp.dll` 放到 `NoRestForTheWicked.exe` 所在目录。 |

正常启动游戏，建议使用无边框窗口。房间里有**至少两名活跃玩家**时，第一次造成或受到有效伤害，面板就会自动出现。切出游戏时自动隐藏。

> WickedMeter 使用本地原生钩子，适配特定游戏版本。请先确认联机规则允许使用此类 Mod，建议在私人房间试用。游戏更新后可能需要等待适配。

**卸载**　退出游戏后，移除由 WickedMeter 安装的 `winhttp.dll` 即可。

## 快捷键

| 按键 | 功能 |
| --- | --- |
| <kbd>F6</kbd> / <kbd>F7</kbd> | 调低 / 调高不透明度，每次 5 个百分点，默认 75%，范围 30%–100% |
| <kbd>F8</kbd> | 隐藏或显示面板 |
| <kbd>F9</kbd> | 清空本场统计 |
| <kbd>F10</kbd> | 隐藏或显示 DPS 曲线 |

不透明度和曲线开关会保存在游戏目录的 `WickedMeter.ini`。

<details>
<summary><strong>一场战斗怎么算？为什么曲线和榜单的 DPS 不一样？</strong></summary>

- **分场**　连续 12 秒没有有效伤害，就结算到最后一击。末击 35 秒后面板隐藏。Boss 长时间转阶段可能分成两场，连续拉怪也可能合并为一场。
- **榜单**　个人 DPS 等于个人对敌伤害除以全队本场用时，分母最少为 1 秒。面板顶部的团队 DPS 按全队对敌伤害计算。
- **曲线**　每秒采样，显示最近 30 秒内各队员对敌 DPS 的 3 秒移动平均，方便看短时爆发。
- **伤害**　按游戏确认的实际生命损失计算，护盾吸收不计。友伤单列，承伤包含友伤和自伤。
- **归属**　对非玩家目标造成的伤害可能包含可破坏物。召唤物、持续伤害和环境伤害若有独立来源，可能无法归到具体玩家。
- **身份**　`#` 后是本次联机的 Actor ID，重连后可能变化。读不到角色名时，会尝试显示联机昵称或队员席位。

</details>

<details>
<summary><strong>面板没出现？查看兼容性与日志</strong></summary>

确认游戏在前台、两人已进入战斗，再按一次 <kbd>F8</kbd> 检查面板是否被隐藏。打开游戏目录中的 `WickedMeter.log`，对照下面的记录。

| 日志 | 含义 |
| --- | --- |
| `DamageResolved ready` | 已接入伤害事件 |
| `Overlay ready` | 面板就绪 |
| `Multiplayer damage received` | 已收到多人伤害数据 |
| `Unsupported build - disabled` | 当前游戏版本不匹配，插件已停用。退出游戏并移除本 Mod，等待适配。 |

如果没有日志，请确认解压后的 `winhttp.dll` 与游戏主程序位于同一目录。

发布包说明中记录的适配版本 `GameAssembly.dll` 的 SHA-256 为

```text
E965622D946DB12B7B69BFDB295D9D7249C75536EC38AC9A08A1BBDBF2280742
```

</details>

[反馈问题或建议](https://github.com/Co1dog/WickedMeter/issues) · [下载包 SHA-256 校验值](SHA256SUMS.txt)

反馈时请附上游戏版本、联机人数和相关日志片段，记得隐去个人信息。两个下载包均附有 MinHook 许可证。
