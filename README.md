# liuer-smart-article-illustrator

<div align="center">

**智能文章配图生成器**

支持文章配图、PPT 信息图、封面图三种模式，8 种预设风格

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude-Code-orange)](https://claude.com/claude-code)

</div>

---

## ✨ 特色功能

### 🎨 8 种专业风格

| 风格 | 适用场景 | 特点 |
|------|---------|------|
| **Light** | 文章配图、Newsletter | 浅色清爽，超细字体，极简设计 |
| **Dark** | 封面图、高冲击力场景 | 深色高对比，单焦点，强视觉冲击 |
| **Minimal** | 技术文档、白皮书 | 极简专业，60% 留白，单色点缀 |
| **Notion** | 技术文档、教程 | 黑色线条 + 白色背景，简约手绘感 |
| **Flat** | 商业文章、博客 | 扁平化设计，色块填充，简洁现代 |
| **Tech** | AI/科技类内容 | 渐变色背景，蓝绿色调，未来科技感 |
| **3D** | 系统架构、技术栈 | 3D 等距视角，立体效果，专业图表 |
| **Cartoon** | 入门教程、科普 | 生动可爱，色彩丰富，亲和力强 |

### 🚀 三种生成模式

- **文章配图模式**：分析文章内容，自动在合适位置生成插图
- **PPT/Slides 模式**：生成批量信息图，支持 JSON prompt 导出
- **Cover 模式**：生成封面图，支持 YouTube、公众号、Twitter、小红书等平台

### 🎯 智能引擎选择

- **Mermaid**：自动生成流程图、架构图、时序图等结构化图形
- **Gemini**：生成创意概念图、场景图、对比图等视觉图形

### 📐 多平台支持

| 平台 | 尺寸 | 宽高比 |
|------|------|--------|
| YouTube | 1280×720 | 16:9 |
| 公众号 | 900×383 | 2.35:1 |
| Twitter | 1200×628 | 1.91:1 |
| 小红书 | 1080×1440 | 3:4 |

---

## 📦 安装

### 方法一：克隆仓库（推荐）

```bash
cd ~/.claude/skills/
git clone https://github.com/scar119/liuer-smart-article-illustrator.git
```

### 方法二：手动下载

1. 下载 [ZIP 文件](https://github.com/scar119/liuer-smart-article-illustrator/archive/refs/heads/main.zip)
2. 解压到 `~/.claude/skills/liuer-smart-article-illustrator/`

### 验证安装

```bash
ls ~/.claude/skills/liuer-smart-article-illustrator/
```

应该看到：`SKILL.md`, `styles/`, `scripts/` 等文件和目录。

---

## 🎬 使用方法

### 文章配图

```bash
# 默认浅色风格
/smart-article-illustrator article.md

# 使用 Notion 手绘风格
/smart-article-illustrator article.md --style notion

# 使用卡通风格
/smart-article-illustrator tutorial.md --style cartoon

# 不生成封面图
/smart-article-illustrator article.md --no-cover
```

### PPT 信息图

```bash
# 生成 PPT 信息图（16:9）
/smart-article-illustrator script.md --mode slides

# 只输出 prompt，不调用 API
/smart-article-illustrator script.md --mode slides --prompt-only
```

### 封面图

```bash
# YouTube 封面
/smart-article-illustrator article.md --mode cover --platform youtube

# 公众号封面
/smart-article-illustrator article.md --mode cover --platform wechat

# 小红书封面
/smart-article-illustrator article.md --mode cover --platform xiaohongshu
```

### 高级用法

```bash
# 指定宽高比
/smart-article-illustrator article.md --aspect-ratio 16:9

# 使用参考图（风格锁定）
/smart-article-illustrator article.md --ref reference.png

# 生成多个候选图
/smart-article-illustrator article.md --candidates 3

# 只使用 Mermaid 引擎
/smart-article-illustrator article.md --engine mermaid
```

---

## ⚙️ 配置文件

### 项目级配置

在项目根目录创建 `.smart-article-illustrator/config.json`：

```json
{
  "references": ["./style-ref.png"]
}
```

### 用户级配置

在用户目录创建 `~/.smart-article-illustrator/config.json`：

```json
{
  "references": ["~/Documents/my-style.png"]
}
```

**优先级**：CLI 参数 > 项目级 > 用户级

---

## 🔑 环境变量

```bash
# 302.ai（推荐）
export OPENROUTER_API_KEY=your-302-api-key-here

# Gemini（备选）
export GEMINI_API_KEY=your-gemini-key
```

---

## 📚 风格选择指南

### 根据内容类型选择

| 文章类型 | 推荐风格 | 命令 |
|---------|---------|------|
| 技术教程 | Notion / Light | `--style notion` |
| 系统架构 | 3D | `--style 3d` |
| AI/科技内容 | Tech | `--style tech` |
| 入门教程 | Cartoon | `--style cartoon` |
| 商业文章 | Flat | `--style flat` |
| 专业报告 | Minimal / Dark | `--style minimal` |

### 根据目标平台选择

| 平台 | 推荐风格 | 宽高比 |
|------|---------|--------|
| YouTube | Dark | 16:9 |
| 公众号 | Light / Flat | 2.35:1 |
| 小红书 | Cartoon | 3:4 |
| 技术博客 | Notion | 3:4 |

---

## 🎨 自定义品牌

### 修改水印

编辑 `styles/brand-colors.md`：

```markdown
| 文字 | `© 你的名字` |
```

### 修改品牌色

编辑 `styles/brand-colors.md` 中的核心色和点缀色。

### 同步更新

修改后同步更新到各个风格文件的水印配置。

---

## 📂 项目结构

```
liuer-smart-article-illustrator/
├── SKILL.md                 # Skill 主文档
├── README.md                # 本文件
├── LICENSE                  # MIT 许可证
├── styles/                  # 风格模板
│   ├── brand-colors.md      # 品牌色板
│   ├── style-light.md       # 浅色清爽
│   ├── style-dark.md        # 深色高对比
│   ├── style-minimal.md     # 极简专业
│   ├── style-notion.md      # Notion 手绘
│   ├── style-flat.md        # 扁平化设计
│   ├── style-tech.md        # 科技感
│   ├── style-3d.md          # 3D 等距视角
│   ├── style-cartoon.md     # 卡通风格
│   └── style-cover.md       # 封面图专用
├── scripts/                 # 脚本工具
│   ├── generate-image.ts    # 图片生成脚本
│   ├── config.ts            # 配置管理
│   ├── cover-learner.ts     # 封面学习系统
│   ├── batch-generate.ts    # 批量生成
│   └── mermaid-export.ts    # Mermaid 导出
├── prompts/                 # Prompt 模板
├── references/              # 参考文档
└── assets/                  # 资源文件
```

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

---

## 📝 许可证

本项目采用 [MIT 许可证](LICENSE)。

---

## 👨‍💻 作者

**六耳玩AI**

- GitHub: [@scar119](https://github.com/scar119)

---

## 📖 相关资源

- [Claude Code 官方文档](https://claude.com/claude-code)
- [302.ai 文档](https://302.ai)
- [Gemini API 文档](https://ai.google.dev/docs)

---

<div align="center">

**Made with ❤️ by 六耳玩AI**

</div>
