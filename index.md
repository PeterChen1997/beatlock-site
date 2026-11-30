---
title: BeatLock 节拍器：哪一端能听歌对拍
description: BeatLock 节拍器 iPhone 版用麦克风听几秒正在放的音乐，测出 BPM 并对齐拍点（Listen，免费不限次）；Android 版是基础节拍器安装包，没有 Listen；Apple Watch 跟 iPhone 的拍头振动，不能单独用。
---

# BeatLock 节拍器

**iPhone 版听几秒正在放的音乐，测出 BPM 并对齐拍点；Android 版是基础节拍器；Apple Watch 跟着 iPhone 振动。**

官网（完整介绍、下载与安装说明）：**[blog.peterchen97.cn/beatlock](https://blog.peterchen97.cn/beatlock/)**

- [支持与常见问题](support.html)
- [隐私政策](privacy.html)

---

## 哪一端能做什么

| | iPhone（iOS 18+） | Android（7.0+） | Apple Watch |
|---|---|---|---|
| 怎么装 | [App Store](https://apps.apple.com/cn/app/id6807074983) | [官网下载安装包](https://blog.peterchen97.cn/beatlock/#android)，不上应用商店 | iPhone 的「Watch」App 里装 |
| 基础节拍器（20–300 BPM、拍号、细分、重音、8 种音色、Tap、预设、相位微调） | 有，免费 | 有，免费 | — |
| Listen 听歌测 BPM 自动对拍 | 有，**免费不限次** | 没有（不开麦克风） | — |
| 对拍校准、训练方案、一起练 | 有（部分要会员） | 没有 | — |
| 跟拍头振动 | — | — | 有，需 iPhone 在播放；手表上不能开始 / 停止 / 改速度，不能单独用 |

以上按在售版本核对：iOS 2.5、Android 2.4，复核日期 2026-11-29。

## 它做什么

**按下就响。** 第一声排在按下后的一小段安全余量处（iPhone 上取 8 毫秒与两倍系统音频缓冲中较大的那个），
不先空等一个拍子；耳朵听到还要再加上输出设备的延迟，蓝牙更长。
拍点按绝对时间网格调度：每一拍都从起点和速度直接算出，不靠「上一拍加一个间隔」累加，调度上没有逐拍累积的误差。

**听几秒，自动跟上（iPhone）。** 对着正在放的音乐按一下 Listen，BeatLock 用麦克风
听出速度和拍点，有把握时从下一个预测拍接管播放；没把握就明说。

**对拍校准（iPhone）。** 每台设备、每条输出线路的延迟都不一样，蓝牙耳机尤其大。
BeatLock 按输出设备分别记住补偿值：外放时可用测试音自动测（Pro），戴耳机时手动微调（免费）。

**Apple Watch。** iPhone 把拍点网格发给手表一次，手表按绝对时间自己排点，跟着拍头振动。

## 免费与会员

免费：BPM 20–300、Tap、拍号与细分、逐拍重音与留空、全部 8 种音色、**Listen 不限次（仅 iPhone）**、
预设（最多 3 首）、拍点相位微调、手动延迟补偿、背景闪烁、触感反馈、后台播放、Apple Watch 振动。没有广告。

- **Go**：自定义分组、节奏型、Swing、复节奏、人声报数、大拍数、逐步提速、预设不限数量。
- **Pro**：包含 Go 全部，另加自动对拍校准、静音训练、弱位点击、练习记录、一起练开房间（加入免费）。
- 可按月 / 按年订阅，也可一次买断。Android 版只卖 Go 永久（激活码）。

## 隐私

没有账号。麦克风录到的原始音频只在内存里参与分析，**不写入磁盘、不上传、也不进日志**。
iPhone 版会发送崩溃与错误报告（Sentry）和匿名使用统计（自建 Umami，可在设置里关闭），都不含录音和你输入的文字；
Android 版两样都不发。详见[隐私政策](privacy.html)。

---

反馈与问题：**peterchendone@gmail.com**
