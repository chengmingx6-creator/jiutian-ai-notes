# 九天 AI 课程笔记

按课程浏览可视化笔记，并通过课堂测验复习知识点。目前包含 Day 1、Day 2 和 Day 2 课堂测验。

**[打开在线笔记](https://chengmingx6-creator.github.io/jiutian-ai-notes/)**

```mermaid
flowchart LR
    A[课程首页] -->|选择课程| B[Day 1 笔记]
    A -->|选择课程| C[Day 2 笔记]
    C -->|自测练习| D[Day 2 课堂测验]
    D -->|回顾知识点| C
```

| 页面 | 功能 |
| --- | --- |
| `index.html` | 课程首页与导航 |
| `day-1.html` | Day 1 笔记 |
| `day-2.html` | Day 2 笔记 |
| `day-2-quiz.html` | Day 2 课堂测验 |

直接打开 `index.html`，或运行 `python3 -m http.server 8000` 后访问本地服务。

GitHub Pages 从 `main` 分支根目录发布。更新网页并推送到本仓库后，等待 Pages 部署成功，原分享网址会显示最新内容。
