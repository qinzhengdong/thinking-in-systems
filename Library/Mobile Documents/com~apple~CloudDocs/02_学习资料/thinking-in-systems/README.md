# 系统之美 · 知识仪表盘 🌀

一个基于《系统之美》（*Thinking in Systems* by Donella H. Meadows）的交互式学习仪表盘，结合 **TicNote 系列硬件产品经理视角**，将系统思考理论落地到真实产品决策中。

🔗 **在线访问**：部署版本

---

## ✨ 核心内容

### 📚 理论体系（来自原著）
- **系统的 3 要素**：元素、连接、目标
- **浴缸模型**：存量、流入、流出、反馈——看懂为什么系统会"看不出变化"
- **反馈回路**：平衡回路（B）vs 增强回路（R）
- **系统崩坏的 8 个陷阱**（按反馈失效逻辑重新分类）
- **12 大杠杆点**（按物理层 → 动力层 → 制度层 → 意图层四层重组）
- **与系统共舞的 15 法则**（按洞见价值分 S/A/B/C 四档，识别核心与注水）

### 🎯 TicNote 产品落地
针对 **TicNote Card / TicNote Pods / TicNote Watch** 三条产品线：
- 共性的 PM 陷阱与杠杆点
- 每条产品线的浴缸模型拆解
- 针对性的范式转换建议

---

## 🛠 技术栈

单文件 HTML，零构建，打开即用：

- **Tailwind CSS**（CDN）
- **Alpine.js**（CDN，提供响应式状态）
- **Vanilla JS + Canvas**（粒子背景、滚动动效）

---

## 🚀 本地预览

```bash
# 方式 1：直接打开
open index.html

# 方式 2：起一个简单的本地服务器
python3 -m http.server 8080
# 然后访问 http://localhost:8080
```

---

## 📦 项目结构

```
.
├── index.html          # 主仪表盘（全部内容在一个文件里）
├── package.json        # 仅用于 Vercel 部署配置
├── vercel.json         # Vercel 部署配置
└── README.md
```

---

## 🎨 功能特性

- 🌗 深色 / 浅色模式切换
- 🔍 全局知识点搜索
- 🃏 翻卡式记忆卡片（flashcard 翻转动画）
- 📊 章节导航 + 滚动进度条
- ✨ IntersectionObserver 分段入场动画
- 🎆 Canvas 粒子背景

---

## 📖 原书信息

- **书名**：《系统之美：决策者的系统思考》（*Thinking in Systems: A Primer*）
- **作者**：Donella H. Meadows

> 本项目是学习笔记 + 个人产品工作映射，所有核心观点版权归原作者所有。

---

## 👤 作者

- **覃政东**（Qin Zhengdong）
- 产品经理 · AI 硬件产品
- 负责 TicNote 系列
