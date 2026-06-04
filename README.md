# ClassPlan AI · 周课表海报生成 Skill

一个开箱即用的**通用 AI Skill**（标准 `SKILL.md` 格式，兼容 Claude、Cursor、Codex 等支持 Skill 的 AI 平台）：用一句话生成精美的「周课表海报」（团课 / 健身课程表），输出为单文件 HTML，内置 **8 套配色**，支持**一键导出 PNG**。

![preview](assets/preview-candy.png)

## ✨ 特性

- **周一~周日 × 上午/中午/晚上** 网格布局，结构清晰
- **智能落位**：跨时段的课按「在哪个时段占时更多」归类；同一时段多节课竖向排布；按需加行，不留大片空白
- **相对时间顺序**：开始更晚的课自动排到该时段更靠下的行
- **8 套配色一键切换**：活力撞色 / 蜜桃 / 清新薄荷 / 樱粉 / 马卡龙 / 深海蓝 / 暗夜霓虹 / 果汁渐变（明亮不油腻）
- **统计卡**：自动展示 节课 / 门店 / 课程 数量
- **一键导出 PNG**：单方案或一次性导出全部 8 套，图片去圆角、仅含海报本体（2x 高清）
- 单文件、零构建，浏览器直接打开即用

| 蜜桃 | 深海蓝 |
|---|---|
| ![peach](assets/preview-peach.png) | ![ocean](assets/preview-ocean.png) |

## 🚀 安装（通用 Skill，适配各 AI 平台）

本仓库是标准 `SKILL.md` 格式，把它放进你所用 AI 工具的个人 skills 目录即可。把 `<skills-dir>` 替换成对应平台的目录：

```bash
# Claude / Claude Code： ~/.claude/skills
# Cursor：              ~/.cursor/skills
# Codex：               ~/.codex/skills
git clone https://github.com/<your-name>/classplan-AI.git "<skills-dir>/classplan-ai"
```

或克隆到任意位置后软链接到对应目录：

```bash
git clone https://github.com/<your-name>/classplan-AI.git
ln -s "$(pwd)/classplan-AI" "<skills-dir>/classplan-ai"
```

重启（或重新加载）你的 AI 工具后，skill 即可被识别。

## 💬 使用

在任意支持 Skill 的 AI 工具中，直接用自然语言描述你的课程即可，例如：

```
帮我用 HTML 做一张本周课表（用 classplan-ai skill），下面是课程信息：
周二 06.02 20:20-21:05 燃动蹦床 第五大道亚运村图书大厦精品馆
周六 06.06 12:10-12:55 燃动蹦床 望京梦秀广场店
...
```

AI 会基于 `templates/schedule.html` 模板，把课程填入网格、套用配色，生成可直接预览/导出的课表海报。

## 📂 目录结构

```
classplan-AI/
├── SKILL.md                 # Skill 主文件（布局规则与工作流）
├── templates/
│   └── schedule.html        # 完整可用的课表模板（8 套配色 + 导出）
├── assets/                  # 预览图
└── README.md
```

## 🛠️ 直接使用模板（不装 Skill 也行）

直接用浏览器打开 `templates/schedule.html`，顶部按钮切换配色，点击「导出当前 / 导出全部」即可下载 PNG。
> 导出依赖 html2canvas CDN，首次需联网。

## License

MIT
