# 组织管理诊断（在线版）

面向中小企业经营者的在线组织健康自测工具，纯前端单页应用，部署在 GitHub Pages 上。用户在线完成 13 道题，查看五维度雷达图、阶段结论、薄弱维度建议和 AI 就绪度评估。

## 功能

- 13 道题，约 3 分钟完成
- 五维度组织健康评估
- 阶段诊断结论与典型信号
- 薄弱维度分析与建议
- AI 就绪度专项评估
- 移动端优先，适配手机屏幕
- 无需注册，不收集账号信息

## 技术栈

- HTML5 + CSS3 + 原生 JavaScript（ES5）
- Tailwind CSS CDN
- Chart.js CDN（雷达图）
- 零构建工具

## 部署

### GitHub Pages

1. 将本目录所有文件推送到 GitHub 仓库
2. 在仓库 Settings → Pages 中选择分支和根目录 `/`
3. 等待几分钟即可访问

### 本地预览

```
python -m http.server 8080
```

然后访问 `http://localhost:8080`。

## 文件结构

```
org-check/
├── index.html          # 主页面，包含所有 section
├── css/
│   └── org-main.css    # 自定义样式（移动端优先）
├── js/
│   ├── org-data.js     # 题目数据、评分逻辑、报告文案
│   ├── org-chart.js    # 雷达图封装
│   └── org-app.js      # 页面状态机、报告渲染
└── README.md
```

## 页面流程

```
welcome → survey（13题） → loading → report
```

## 说明

本工具为标准化在线自测工具，结果用于组织管理现状的自我梳理与参考，不含人工报告解读、组织咨询或定制方案。

## 许可

仅供个人使用。
