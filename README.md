# 九天 AI 课程笔记

按课程浏览可视化笔记，并通过课堂测验复习知识点。目前包含 Day 1 至 Day 6 的笔记和 Day 2 至 Day 5 的课堂测验。

**[打开在线笔记](https://jiutian-ai-notes-chengming.opalescentcrab64.chatgpt.site/)**

```mermaid
flowchart LR
    A[课程首页] -->|选择课程| B[Day 1 笔记]
    A -->|选择课程| C[Day 2 笔记]
    A -->|选择课程| E[Day 3 笔记]
    A -->|选择课程| G[Day 4 笔记]
    A -->|选择课程| I[Day 5 笔记]
    L[Day 6 笔记]
    A -->|选择课程| L
    C -->|自测练习| D[Day 2 课堂测验]
    D -->|回顾知识点| C
    E -->|自测练习| F[Day 3 课堂测验]
    F -->|回顾知识点| E
    G -->|自测练习| H[Day 4 课堂测验]
    H -->|回顾知识点| G
    I -->|自测练习| J[Day 5 课堂测验]
    J -->|回顾知识点| I
```

| 页面 | 功能 |
| --- | --- |
| `index.html` | 课程首页与导航 |
| `day-1.html` | Day 1 笔记 |
| `day-2.html` | Day 2 笔记 |
| `day-3.html` | Day 3 笔记 |
| `day-4.html` | Day 4 笔记 |
| `day-5.html` | Day 5 笔记 |
| `day-6.html` | Day 6 笔记，含数字人与代码剪辑、直播切片、热点和发布准备 |
| `day-2-quiz.html` | Day 2 课堂测验 |
| `day-3-quiz.html` | Day 3 课堂测验与成绩单 |
| `day-4-quiz.html` | Day 4 课堂测验与成绩单 |
| `day-5-quiz.html` | Day 5 课堂测验与成绩单 |

直接打开 `index.html`，或运行 `python3 -m http.server 8000` 后访问本地服务。

网站通过 Sites 托管，任何持有上方链接的人都可以访问。本仓库保存可公开的网页源码。

更新时同时推送本仓库并重新发布同一个 Sites 项目，保持分享链接不变。原始转写与设计素材保存在独立的私有资料仓库中。
