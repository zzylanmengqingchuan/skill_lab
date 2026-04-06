# Skill 分享合集：GitHub 上有趣的 Skill

这是一个LaTeX 书稿项目，当前主题为《Skill 分享合集：GitHub 上有趣的 Skill》。

这本书主要记录我在实际使用过程中觉得有用、有趣、值得分享的 GitHub Skill，包括它们的用途、适用场景、使用体验，以及部分真实案例。

## 当前内容

目前书稿已经包含以下部分：

- 自定义封面页
- 自动生成目录
- “写在前面”介绍页
- Skill 基础概念说明
- 多个 GitHub Skill 的推荐与使用体验

当前已整理的 Skill 包括：

- Draw.io Architecture Skill
- Remotion Video Skill
- Last30Days Skill
- Claude Scientific Skills
- 教学幻灯片编排系统
- Frontend Slides
- Career Skill
- Style Extractor
- Codebase to Course
- Superpowers

## 项目结构

```text
.
├── elegantbook-cn.tex        # 中文主文件
├── elegantbook-en.tex        # 模板自带英文示例
├── elegantbook.cls           # ElegantBook 类文件
├── reference.bib             # 参考文献文件
├── figure/                   # 图片资源
├── image/                    # 模板附带图片
└── README.md
```

## 编译方式

建议使用 `XeLaTeX` 编译，当前项目可直接使用：

```powershell
latexmk -pdfxe -interaction=nonstopmode elegantbook-cn.tex
```

编译完成后会生成：

```text
elegantbook-cn.pdf
```

## 作者信息

- 公众号：阑梦清川
- 知识星球：阑梦清川的 AI 学习社群

## 版权与来源

本项目基于 `ElegantBook` 模板进行改写和定制，保留模板原有许可要求。若你公开发布仓库，建议同时注明：

- 本书稿为基于 ElegantBook 的二次定制项目
- 模板原始项目地址：<https://github.com/ElegantLaTeX/ElegantBook>

## 后续计划

后续会继续补充更多值得推荐的 Skill，并持续优化：

- 排版细节
- 插图与案例
- 章节结构
- 书稿整体可读性
