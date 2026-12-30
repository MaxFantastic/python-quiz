<div align="center">

<img src="./docs/assets/banner.svg" alt="Python 选择题训练 Banner" width="100%" />

# Python 选择题训练

**专为 iPhone 主屏幕独立 App（PWA）与 PC 浏览器设计的 Python 程序设计刷题应用**  
346 道精选习题与课件专项 · 346/346 全库逐题解析 · 升级保留本地学习记录

<p>
  <a href="https://maxfantastic.github.io/python-quiz/">
    <img src="https://img.shields.io/badge/立即在线刷题-GitHub%20Pages-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="在线刷题" />
  </a>
  <img src="https://img.shields.io/badge/Version-v7.4.0-101827?style=for-the-badge" alt="Version v7.4.0" />
  <img src="https://img.shields.io/badge/Questions-346%20Items-ffd43b?style=for-the-badge" alt="346 Questions" />
  <img src="https://img.shields.io/badge/iOS%20PWA-Safe--Area%20Tuned-0f172a?style=for-the-badge&logo=apple&logoColor=white" alt="iOS PWA Tuned" />
</p>

[在线打开](https://maxfantastic.github.io/python-quiz/) · [题库覆盖一览](#-题库覆盖一览共-346-题) · [核心特性](#-核心特性) · [iPhone 主屏幕与更新](#-iphone-安装与版本更新说明) · [版本演进](#-版本演进记录)

</div>

---

## 📱 在线刷题

> **直接访问 GitHub Pages**：**[https://maxfantastic.github.io/python-quiz/](https://maxfantastic.github.io/python-quiz/)**  
> 同时适配桌面浏览器、iPhone Safari 与「添加到主屏幕」独立全屏模式。

---

## 📚 题库覆盖一览（共 346 题）

首页总题数动态读取 [`questions.json`](./questions.json) 与 [`version.json`](./version.json)，旧习题章节与新课件专项分开清晰展示：

| 分类 | 章节 / 专题 | 题量 | 说明 |
| :--- | :--- | :---: | :--- |
| **原始习题** | 《习题 1》至《习题 13》 | **126 题** | 完整保留原题 ID，覆盖第 1–13 章并实现逐题解析与代码推导全覆盖 |
| **第 0 讲** | 绪论 | **12 题** | 附标准单选答案、解析与原课件页码 |
| **第 1 讲** | 基础知识 | **24 题** | 附标准单选答案、解析与原课件页码 |
| **第 2 讲** | 算法和顺序结构 | **14 题** | 附标准单选答案、解析与原课件页码 |
| **第 3 讲** | 选择结构 | **16 题** | 附标准单选答案、解析与原课件页码 |
| **第 4 讲** | 循环结构 | **19 题** | 附标准单选答案、解析与原课件页码 |
| **第 5 讲** | 列表 | **31 题** | 附标准单选答案、解析与原课件页码 |
| **第 6 讲** | 函数与模块 | **24 题** | 附标准单选答案、解析与原课件页码 |
| **第 7 讲** | 字典与集合 | **20 题** | 附标准单选答案、解析与原课件页码 |
| **第 8 讲** | 字符串与正则表达式 | **24 题** | 附标准单选答案、解析与原课件页码 |
| **第 9 讲** | 文件操作 | **20 题** | 附标准单选答案、解析与原课件页码 |
| **第 10 讲** | 异常和程序健壮性 | **16 题** | 附标准单选答案、解析与原课件页码 |
| **合计** | 原始习题（第 1–13 章）+ 课件第 0–10 讲精选 | **346 题** | — |

---

## ✨ 核心特性

- **原汁原味的移动端单页体验**：针对 iPhone Safari 与独立主屏幕 PWA 深度调优（`viewport-fit=cover`、视口内固定底部 Dock 导航、安全区域背景补色与纵向 `space-between` 分布），兼顾单手操作与视觉平衡。
- **不丢失记录的无感升级**：持续沿用 `pythonQuizIphone.v1` 本地 `localStorage` 存储键，版本与题库扩容后自动保留历史错题本与累计统计。
- **下拉检查更新与离线可用**：集成 `sw.js` 离线缓存与版本感知（当前 `V7.4.0` / build `2026-12-30.1`），支持界面下拉刷新与手动检测题库更新。
- **全库 346 题逐题解析**：126 道课堂习题与 220 道课件精选均提供清晰答案解析（含代码逐步推导与易错点提示），课件新题另附原课件页码定位。

---

## 📲 iPhone 安装与版本更新说明

### 添加到主屏幕
1. 使用 iPhone **Safari** 打开 [https://maxfantastic.github.io/python-quiz/](https://maxfantastic.github.io/python-quiz/)。
2. 点击「分享」→ **「添加到主屏幕」**，即可作为独立 App 全屏启动。

### 已安装旧版如何平滑刷新题库
- 无需删除重装主屏幕 App：保持联网并关闭 App 后，先在 Safari 中刷新一次线上网址，再重新打开桌面图标即可看到最新题量与版本。
- **请勿清除 Safari 网站数据**，否则本机保存的错题与做题统计将被清空（记录仅存本机浏览器 `localStorage`，不上传服务器）。

---

## 🚀 本地预览与版本演进

### 本地启动预览

```powershell
python -m http.server 8000
```

随后访问 `http://127.0.0.1:8000/`。

<details>
<summary>点击展开：V2 至 V7.4.0 移动端适配与版本演进记录</summary>

项目经历了针对 iPhone 独立 App 视口与安全区的连续精细打磨，仓库内完整保留了各阶段技术变更说明：

- **V2（186 题扩库与课件溯源）**：[`README_iPhone.txt`](./README_iPhone.txt)
- **V4 / V5 / V6 / V7 主版本迭代**：[`README_V4_UPDATE.txt`](./README_V4_UPDATE.txt) · [`README_V5_UPDATE.txt`](./README_V5_UPDATE.txt) · [`README_V6_UPDATE.txt`](./README_V6_UPDATE.txt) · [`README_V7_UPDATE.txt`](./README_V7_UPDATE.txt) · [`README_REPAIR.txt`](./README_REPAIR.txt)
- **V7.0.1 – V7.0.5 iOS 安全区与底部 Dock 精修**：[`README_V7_0_1_HOTFIX.txt`](./README_V7_0_1_HOTFIX.txt) · [`README_V7_0_2_DIAGNOSTIC.txt`](./README_V7_0_2_DIAGNOSTIC.txt) · [`README_V7_0_3_BOTTOM_DOCK.txt`](./README_V7_0_3_BOTTOM_DOCK.txt) · [`README_V7_0_4_SAFE_AREA_EXTENSION.txt`](./README_V7_0_4_SAFE_AREA_EXTENSION.txt) · [`README_V7_0_5_LAYOUT_BALANCE.txt`](./README_V7_0_5_LAYOUT_BALANCE.txt)

</details>
