<div align="center">

# wechat-article.skill

> *「技术写得能落地，情绪写得像日记」*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/skills.sh-Compatible-green)](https://skills.sh)

<br>

**一个面向公众号的写作 Skill：技术类保留强冲突标题，但不标题党；情感类更像个人日记，不端着，不说教。**

<br>

[看效果](#效果示例) · [安装](#安装) · [它做了什么](#它做了什么) · [工作流](#工作流) · [仓库结构](#仓库结构)

</div>

---

## 效果示例

### 技术类（强冲突标题 + 可落地）

```
用户      ❯ 写一篇：为什么GPU compute为0？选卡错误怎么毁了你的训练

Skill     ❯ 先别急着怀疑代码。
            你看到的“compute=0%”，往往不是显卡不工作，
            而是关键算子被后端悄悄 fallback 到 CPU。

            **结论先行：做 LLM/Transformer，生态(算子支持) > 显存 > FLOPS。**

            下面我会按：现象 → 原理 → 复现 → 修复 → 速查表，把坑讲透。
```

### 情感类（个人日记感）

```
用户      ❯ 写一篇：写给2027高考生的话（更像日记，不要鸡汤）

Skill     ❯ 那几天我每天都在发烧。
            不是“咬牙坚持”的那种热血，是那种连坐直都费劲的虚。

            我突然明白：很多努力，其实只是为了让自己心里踏实。
            **踏实不等于有效。**

            我想把这段写给你。
            不为了让你更拼，只为了让你更清醒。
```

---

## 安装

如果你在用 skills.sh / Claude Code：

```bash
npx skills add <your-org-or-user>/wechat-article-skill
```

本仓库也提供了一个清晰的文件组织，你可以直接拷贝到自己的 Skill 目录使用。

---

## 使用

在对话里直接说人话即可：

```
> 写公众号：从孤岛到集群，一篇搞懂 Anaconda / Docker / Kubernetes
> 写推文：为什么GPU compute为0？（给出复现 + 排查清单）
> 写年终总结：更像日记，不要说教
> 写给2027高考生的话：克制、真诚、留白
```

你也可以显式指定：
- 文章类型：`tech` / `emotion`
- 模式：`quick` / `standard` / `deep`
- 目标字数、受众、素材、要不要 SEO/润色

---

## 它做了什么

这个 Skill 把“公众号写作”拆成可复用的五个层：

| 层 | 说明 |
|---|---|
| **怎么起标题** | tech 保留强冲突但不夸大；emotion 更像日记标题 |
| **怎么组织结构** | tech 先症状→原理→落地→速查；emotion 片段→转折→收束 |
| **怎么写段落** | 控制段落行数与节奏，重点句独立成段 |
| **怎么排版** | 小标题层级、空行、引用、代码块、表格规范 |
| **什么不说** | 高风险词/低质表达替换，避免引战与攻击 |

### 诚实边界

- 不替你“编事实”：技术类的结论必须可落地、可证伪
- 不保证“爆款”：它优化的是结构与表达，不是平台算法
- 情感类不强行输出“正确答案”：允许停顿与留白

**不写清楚边界的写作 Skill，很容易变成标题党生成器。**

---

## 工作流

默认是一个可控的写作流水线：

1. `system`：确定文章类型（tech / emotion）与写作原则
2. `outline`：标题候选 + 大纲（含字数分配、配图建议）
3. `writing`：按模板写全文（含金句密度、排版约束）
4. `polish`：二次润色（更顺、更稳、更像你）
5. `seo`：标题/摘要/关键词优化（不堆砌、不虚假承诺）

---

## 仓库结构

```
skills/
  wechat-article/
    skill.yaml
    prompts/
      system.md
      outline.md
      writing.md
      polish.md
      seo.md
    templates/
      standard.md
      review.md
      tutorial.md
      story.md
    rules/
      style.yaml
      format.yaml
      forbidden.yaml
    examples/
      sample-articles/
config/
  skills.yaml
output/
  wechat-articles/
```

---

## 许可证

MIT — 随便用，随便改，随便写。
