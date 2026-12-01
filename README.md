# my-lesson · 课程精讲讲义

三门课的课堂笔记，逐页提炼课件、补齐推导、统一排版。每章都是**单文件 HTML**：样式、目录、插图、PPT 原页全内嵌，可离线阅读、可直接打印——正文讲到哪，对应的 PPT 原页就附在那一节末尾，不用再翻课件。

在线浏览：<https://ka0j1ovo.github.io/my-lesson/>

## 课程

| 课程 | 章节 | 目录 |
|---|---|---|
| 信号与系统 | 第 1、2、4 章 | [`signals-systems/`](signals-systems/) |
| 半导体器件物理 | 第 1–5 章（含双极型晶体管） | [`semiconductor-physics/`](semiconductor-physics/) |
| 数字集成电路设计 | 第 3–7、10–12 章 | [`digital-ic/`](digital-ic/) |

## 目录结构

```
index.html                    首页（三门课）
├─ signals-systems/index.html        课程目录 → 第 1、2、4 章
├─ semiconductor-physics/index.html  课程目录 → 第 1–5 章
├─ digital-ic/index.html             课程目录 → 第 3–7、10–12 章
├─ pdf/<课程>/                        原始课件（构建用，不发布）
└─ _build/                            构建脚本、内容模块、渲染缓存
```

导航三层：**首页 → 课程章节目录 → 笔记**。每页笔记左上角有「← 课程名」回到课程目录。

## 每章有什么

- **左侧目录**：小节级锚点，滚动时自动高亮。
- **PPT 原页**：每个大节（h1）末尾一节「📄 本节 PPT 原页」，两列缩略图，标注页号与幻灯片标题，**点击可放大**；封面、目录、致谢、空白页已自动剔除。
- **正文**：提示框（补充/推导/易错/记住/例题/考点）、公式编号、表图编号。
- **阅读工具**：右下角 🔍 搜索、✏️ 标注。

## 本地查看

直接双击 `index.html`；或起一个静态服务器模拟线上环境：

```bash
python -m http.server 8000
# 打开 http://localhost:8000/
```

## 重新构建

```bash
python _build/build_site.py      # 注入工具/返回按钮/PPT 原页，重写两级目录
```

只处理一章的 PPT 原页：

```bash
python _build/inject_pages.py "digital-ic/数字集成电路设计_第3章_MOS器件_精讲讲义.html"
```

## 说明

- 仓库放的是整理后的 HTML 讲义与构建脚本；`pdf/` 下是原始课件，供重新生成插图与 PPT 原页用。
- 内容依据课堂课件整理，如与课堂讲述不一致，以任课教师要求为准。
