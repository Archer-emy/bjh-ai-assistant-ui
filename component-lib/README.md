# 百家号AI助手 - 组件库 · Figma 设计稿还原

## 项目简介

基于 Figma 设计稿「百家号AI助手-交付版本」构建的 Web 组件库。

- **组件总数**: 23 个
- **设计还原度**: 1:1（尺寸/颜色/圆角/字体均从 Figma 提取）
- **Figma 文件**: [百家号AI助手-交付版本](https://www.figma.com/design/32GY9g21r9hyg4d9WKlBAu)

## 文件结构

```
component-lib/
├── tokens.css              # Design Tokens（颜色/字体/间距/圆角/阴影）
├── tokens-preview.html     # 设计令牌可视化预览
├── button-preview.html     # Button 按钮（7变体×4尺寸×5状态）
├── input-preview.html      # Input / Textarea / InputNumber / Select / Search
├── composite-preview.html  # Card / Chat / Modal / Popover / Notification / Badge
├── remaining-preview.html  # Toast / Tabs / Table / Tag / Progress / Radio / Checkbox / Divider / Drawer / Empty / Skeleton
├── home-page.html          # 首页完整实现（按 Figma 节点逐一沉淀）
├── node-checklist.html     # Figma 节点→组件映射清单
└── index.html              # 组件库总览导航页
```

## 组件清单

| 步骤 | 组件 | Figma 来源 |
|------|------|-----------|
| 1 | Design Tokens | 颜色 + 文本样式提取 |
| 2 | Button 按钮 | Button 按钮 320×40px |
| 3 | Input 输入框 | Input 662×40 / Textarea 662×83 / InputNumber 48×28 |
| 4 | 复合组件 (Card/Chat/Modal/Popover/Badge/Notification) | 对话内容 / 记忆弹窗 / 徽章通知卡 |
| 5 | 基础组件 (Toast/Tabs/Table/Tag/Progress/Radio等) | 全部 Figma 对应组件 |
| 6 | 首页完整实现 | ✅对话 1440×1423（9个节点） |

## 设计令牌概览

| 类别 | 关键值 |
|------|--------|
| 主色 | `#3855D5` |
| 字体 | PingFang SC / Baidu Number |
| 圆角 | 4px / 6px / 8px / 12px |
| 边框 | `#EAEAEA` / `#D5D6D9` / `#EAECF3` |
| 背景 | `#F2F4F7` |

## 使用方式

直接在浏览器中打开任意 HTML 文件即可预览对应组件。

首页入口：打开 `index.html` 可导航到所有预览页面。
