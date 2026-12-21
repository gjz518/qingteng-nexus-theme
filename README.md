# 青藤 · Qingteng Nexus — Antigravity UI Theme Plugin

深空黑曜石基底、全息棱镜霓虹配色、青藤叶片轨道星图与双色网格 HUD 动态壁纸的 Antigravity 科幻暗色主题插件。

## 特性

- **配色体系**：深空黑曜石画布 (`#03050D`) + 霓虹青 (`#00F0FF`) + 赛博紫 (`#A855F7`) + 棱镜粉 (`#F472B6`) + 曜金 (`#F5D061`) + 翡翠绿 (`#34D399`)，所有正文、按钮、代码与注释均通过 WCAG AA 对比度校验。
- **轻量动态 SVG 壁纸**（支持 `prefers-reduced-motion` 自动降级）：
  - `home-dark.svg`：青藤叶片棱镜 + 三层旋转霓虹轨道雷达、四色星云光斑与 48px 漂移双色透视网格。
  - `chat-dark.svg`：深空底色 + 微弱四角星云光晕与极淡 CRT 扫描线，保证长文本与代码块清晰可读。
  - `chat-column-dark.svg`：贴合阅读区边缘的青/紫 HUD 边角括号与全息棱镜扫光侧轨。

## 安装方法

### Windows (PowerShell)

```powershell
git clone https://github.com/gjz518/qingteng-nexus-theme.git "$env:USERPROFILE\.gemini\config\plugins\qingteng-nexus-theme"
```

### macOS / Linux

```bash
git clone https://github.com/gjz518/qingteng-nexus-theme.git ~/.gemini/config/plugins/qingteng-nexus-theme
```

## 启用主题

克隆完成后，在 Antigravity 中打开 **Settings > Appearance > Preset**，选择 **青藤 · Qingteng Nexus** 即可生效（如未立即刷新，重启一次应用即可）。
