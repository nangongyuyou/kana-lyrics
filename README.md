<div align="center">

<img src="screenshots/app-icon-256.png" alt="日语魔法使图标" width="112">

# 日语魔法使（v3.8.0）

**从五十音一路学到新标日 9,117 词与 1,762 常用汉字 · 100% 离线免费零广告 · Android & iOS 双端正式版**

[![Version](https://img.shields.io/badge/Version-v3.8.0-E8674A?style=flat-square)](https://github.com/nangongyuyou/kana-lyrics/releases/tag/v3.8.0)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS%20(IPA)-1F8A7A?style=flat-square)](https://github.com/nangongyuyou/kana-lyrics/releases/tag/v3.8.0)
[![Algorithm](https://img.shields.io/badge/Memory-Multi--Layer%20FSRS--5-C88A20?style=flat-square)](#核心记忆引擎多层-fsrs-5)
[![Audio](https://img.shields.io/badge/Audio-22%2C874%20Offline%20Clips-4A7C59?style=flat-square)](#五大核心模块)
[![QQ Group](https://img.shields.io/badge/QQ%E4%BA%A4%E6%B5%81%E7%BE%A4-231071190-12B7F5?style=flat-square)](http://qm.qq.com/cgi-bin/qm/qr?_wv=1027&k=sKP5xRbFa8Vabqyzh5Vinwp6Oa30SdL3&authKey=bkZi51mqxj5ga%2FE2S%2FklSCovzVOF0y9peEf0hz1rr44z7qv4eVXsfLDPjTS3HEau&noverify=0&group_code=231071190)

<br>

<img src="screenshots/v380-hero-banner.png" alt="日语魔法使 v3.8.0 全景展示" width="100%">

</div>

---

## 💬 交流与反馈 QQ 群

> **欢迎加入QQ群交流以及反馈bug：** [**点击一键加入 QQ 群 ↗**](http://qm.qq.com/cgi-bin/qm/qr?_wv=1027&k=sKP5xRbFa8Vabqyzh5Vinwp6Oa30SdL3&authKey=bkZi51mqxj5ga%2FE2S%2FklSCovzVOF0y9peEf0hz1rr44z7qv4eVXsfLDPjTS3HEau&noverify=0&group_code=231071190)  
> 如无法直接跳转，请复制群号在 QQ 中搜索加入：**`231071190`**（App 首次引导页与「设置」顶部也内置了一键复制群号按钮）

---

## 📦 v3.8.0 双端下载（加密正式版）

> 前往 [**v3.8.0 Release 发布页**](https://github.com/nangongyuyou/kana-lyrics/releases/tag/v3.8.0) 下载最新安装包。  
> **老用户无缝升级提示**：本次由原名升级为 **「日语魔法使」** 并启用全新图标，Android 包名与 iOS Bundle ID 均保持 `com.kana.lyrics` 不变，**直接覆盖安装即可 100% 保留全部历史学习记录与记忆曲线**。

| 平台与版本 | 下载文件 | 体积 | 核心特性 |
| :--- | :--- | :---: | :--- |
| **Android 正式签名版** | [`NihongoMage-3.8.0-release.apk`](https://github.com/nangongyuyou/kana-lyrics/releases/download/v3.8.0/NihongoMage-3.8.0-release.apk) | **94.2 MB** | 内置 **22,874** 条高保真 Opus 离线语音、**179** 张手绘教学插画与 **104** 课离线辞典；全新 **App 内一站式自动更新**（测速下载 → 校验 → 调起安装 → 安装后自动清理安装包）；自适应珊瑚橙图标与原子存档回滚保护 |
| **iOS 未签名自签版** | [`NihongoMage-3.8.0-unsigned.ipa`](https://github.com/nangongyuyou/kana-lyrics/releases/download/v3.8.0/NihongoMage-3.8.0-unsigned.ipa) | **210.4 MB** | 原生 Swift `WKWebView` 容器，补齐 **22,874 / 22,874（100%）** 条全量 AAC `.m4a` 离线语音；支持静音键播音、后台存档防丢保护与回前台无重载续学、学习备份直通「文件」App |

<details>
<summary>🔐 <b>SHA-256 校验码与 iOS 自签安装指南（点击展开）</b></summary>

- **Android APK SHA-256**：`2072c27bd1f819b2bb2bcfcfef51c999f587ea80f664e8a3414c60301ae2b3c2`
- **iOS IPA SHA-256**：`1c1d58d22094971acd12d1933adb3bfb09eac35f4852cbebc065fc5c584688ed`

**iOS 未签名 `.ipa` 安装方式**：
- **巨魔（TrollStore）**：直接把 `.ipa` 分享到 TrollStore 安装，**永久有效不掉签**。
- **免费 Apple ID 自签（SideStore / AltStore / Sideloadly / 爱思助手）**：拖入 `.ipa` 签名安装（7 天续签一次，SideStore 支持手机端无线续签）。
- **个人 / 企业证书（轻松签 ESign / 全能签 / Feather）**：直接导入 `.ipa` 签名安装。

</details>

---

## 🆕 v3.8.0 重磅更新

- **全新品牌与定制图标**：正式更名为 **「日语魔法使」**，换装软件原版珊瑚橙渐变定制图标（同步适配 Android 自适应图标圆角/圆形遮罩与 iOS 高清无透明通道 AppIcon），告别单一假名工具定位。
- **Android 应用内自动更新闭环**：告别手动跳浏览器翻找安装包！现在点击「立即下载并安装」后，App 内自动按直连/多国内镜像实时测速择优、展示实时下载进度与网速、后台自动完成 **SHA-256 + 同签名/包名完整性校验**、引导未知来源授权并自动续装，**安装完成后自动清理缓存安装包**，零存储残留。
- **内置 QQ 交流反馈入口**：首次引导首页与「设置 → 常用」最顶部置顶加入 QQ 群入口，支持一键唤起 QQ 加群，并提供防跳转失败的 **「一键复制群号：231071190」** 按钮（原生剪贴板 + Web 双兜底）。
- **双端底层稳定性加固**：iOS 补齐全部 **22,874 / 22,874** 条离线 `.m4a` 语音并修复切后台存档与回前台重载问题；Android 优化加密资产流式读取与硬件加速弹窗稳定性。

---

## 🎯 五大核心模块

<div align="center">
<img src="screenshots/v380-feature-banner.png" alt="离线辞典宝藏、大字五十音表、四维统计大厅与 App 内自动更新" width="100%">
</div>

### 1. 五十音主线 · 平片双流体水箱 × 大字全景图谱 × 满屏大字反馈
- **平片一致单一事实源 + 双向连续配平**：首页双流体水箱、统计页偏离度、30 日走势与主调度器共用同一套算法；**片弱补片、平弱补平**，认读与清音手写独立曝光不互扰。
- **阶梯熟练度 & 平滑阶段过渡**：清音 → 浊音/半浊音（初学自带清音对照）→ 拗音（同基字三拍成组）→ 外来音平滑衔接；成熟记忆采用逐级防悬崖退级，不因一次笔误打回重学。
- **大字舒展五十音全景表 & 纯假名单词轮换池**：6 档熟练度色阶一眼定位薄弱行；假名拼填与假名单词默写维护独立 3～5 词在考池（连对 3 次毕业、前 3 次出错延至 6 次巩固），**零污染单词库进度**。

### 2. 单词工作室 · 104 课双色大字单词桌 × 全新统一辞典
- **《新版标准日本语》9,117 词 100% 真人原声**：主页直显「上次学习」续学卡；课内单词卡升级为 **左半进辞典、右半点发音** 的双色大字分割卡，汉字逐字假名精准对齐。
- **104 / 104 课教材要点总结 + 离线辞典宝藏**：每课顶部置顶核心语法/课文/练习总结卡；辞典详卡汇聚五库 **8,003** 条 NHK 声调折线与无声化标记、**6,669** 条搭配、**6,796** 条例句、**309** 条明鏡用法注意、**179** 张直配《絵でわかる》手绘教学插画，整卡点击即可播音。
- **卡片快刷 × 默写双核心**：左滑不会 / 上滑吃力 / 右滑熟悉；默写支持手写、打字、纸写三种模式，纸写自带 `0.75×` 慢速听觉卡，翻面自动播音并展示同音/形近易混与自他动词配对。

### 3. 汉字独立逐步解锁 · 1,762 字 100% 简体中文 + 零剧透默写
- **彻底告别英文释义与乱码部首**：全库 **1,762 / 1,762** 常用汉字 100% 规范简体中文释义与部首名，内置 **2,395** 条音训真人录音、KanjiVG 动画笔顺、日/简/旧三形对照与形近部件家族。
- **新字首见速认卡 + 零剧透默写**：首次遇到未解锁新字自动呈现满屏大字速认卡；默写全库 NFKC 零剧透，多音字按语境例词精准判定读音。

### 4. 四维统计大厅 & 4 标签设置中心
- **总览 / 假名 / 单词 / 汉字四维统计**：跨页计数严格同源对齐，内置 30 日曲线、平片相对偏离度与错题印章墙一键开练。
- **浅色温纸 / 深色护眼双主题**：4 标签设置中心（常用 / 题型 / 数据关于 / 指南）支持刷题零动效、自定义每日学新上限、一键复制诊断日志、本地 JSON 自动/手动备份与 App 内智能自动更新。

---

## 🖼️ 更多界面实拍

<table>
<tr>
  <td align="center"><img src="screenshots/v380-01-onboarding.png" width="210" alt="首次引导与QQ群卡片"><br><sub><b>全新引导 · QQ 群一键复制</b></sub></td>
  <td align="center"><img src="screenshots/v380-03-word-lesson.png" width="210" alt="104课双色大字单词桌"><br><sub><b>104 课双色大字 · 教材总结</b></sub></td>
  <td align="center"><img src="screenshots/v380-05-dict-detail.png" width="210" alt="全新统一词典详卡"><br><sub><b>统一词典顶卡 · 声调与例句</b></sub></td>
  <td align="center"><img src="screenshots/v380-09-settings-qq-dark.png" width="210" alt="设置首页置顶QQ群与深色护眼"><br><sub><b>设置置顶 QQ 群 · 深色护眼</b></sub></td>
</tr>
</table>

---

## 🧠 核心记忆引擎（多层 FSRS-5）

- **三维物理参数 + 题数/时间混合刻度**：为每个假名、单词、汉字维护独立的稳定性 $S$、难度 $D$ 与实时回忆概率 $R$；练得多按题数推进，休息时按自然天数衰减。
- **低正确率精准滞回闸门**：假名 / 单词 / 汉字分技能独立统计，连错自动暂停推新并优先清理薄弱池，连对恢复后保留温和过渡再恢复学新。
- **双端隐私与资产保护**：100% 本地离线运行，学习进度以原子写入＋`.bak` 自动回滚机制保存在本机（Android 定期自动备份至「下载/五十音」，iOS 支持「文件」App 直接导出）；核心学习脚本与资产采用 `KANAENC2`（Gzip + AES-256-GCM）纯内存按需解密。
- **全量回归验证**：本地 **215 项**核心算法与 UI 不变量测试、**21 项**品牌与更新交互测试及 **12 组**原生更新器单元测试全部 100% 通过。

---

## 📜 素材致谢与许可

- 核心代码与 FSRS 调度算法：MIT License
- 语音合成：**VOICEVOX:春日部つむぎ**（依官方角色条款署名）
- 真人语音、辞典与例词：[Kanji alive](https://kanjialive.com)（CC BY 4.0）、[Lingua Libre](https://lingualibre.org) / Wikimedia Commons（CC BY 4.0）、新标准日本语教材词表与离线辞典参考数据（仅作个人学习用途）
- 汉字矢量笔顺：[KanjiVG](https://kanjivg.tagaini.net)（CC BY-SA 3.0）
- 界面字体：资源圆体 Resource Han Rounded（SIL OFL 1.1）
