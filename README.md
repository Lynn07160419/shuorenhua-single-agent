# 说人话 · 单 Agent 修订版

一个入口处理起草、续写、润色、局部修订和审阅，中文为主，也支持英文。先读作者最新的手改、题意和前后文，再按读者需要选材。只想知道哪里有问题时，可以明确说“只审不改”。

本地维护只改 [skills/shuorenhua](skills/shuorenhua/SKILL.md) 这一份。多个客户端可以分别链接到这个子目录。请保留源码目录的位置，避免链接失效。申请与评语见[按场合写作](skills/shuorenhua/references/writing-context.md)，去套话可查[中文表达对照](skills/shuorenhua/references/chinese-examples.md)，完整[语言审阅](skills/shuorenhua/references/review/review-language-expression.md)和[防御性表达识别](skills/shuorenhua/references/review/identify-defensive-writing.md)按需使用。

**拿掉这半句，读者会少知道什么？** 这是本版改稿时先问的问题。

> 原稿　这次更新充分彰显了团队的创新精神。它新增导出、搜索和批量重命名。
>
> 改后　这次更新加入了导出、搜索和批量重命名三项功能。

更新日志里，读者想知道能用哪些功能。换成评奖意见，如果评的正是团队的创新能力，判断和理由都要留下。更多例子见[改写对照](skills/shuorenhua/references/examples.md)。

## 在 Codex 里调用

在输入框里写 `$shuorenhua`，再附上原文或指定文件。以下三种用法任选一种。

**直接改稿**

```text
$shuorenhua 把这段话改自然，保留我的语气、数字和引文。只给改稿。

新排班并非从一开始就没有成效。头两周，晚班缺岗从 6 次降至 2 次。第三周又回到 6 次。
```

**理顺论文**

```text
$shuorenhua 润色我上传的论文引言。允许重排段落，先交代提出问题所需的背景。
保留文献标注、研究范围和不确定的表述，不补充新材料。
```

**只审稿**

```text
$shuorenhua 只标问题，不改写。请指出哪里在回应没人提出的质疑，
哪里在读者还不知道背景时就得出了结论。每处引用原句，说明理由。
```

也可以用自然语言描述编辑任务。想指定本版时，直接点名更稳。详见 [Codex 技能调用说明](https://learn.chatgpt.com/docs/build-skills#how-chatgpt-and-codex-use-skills)。

## 安装

已经安装过其他版本的 `shuorenhua` 时，先备份旧版，选择一份保留在技能目录中。同名技能可能同时出现在列表里。

### 让 Codex 安装

把下面这句话发给 Codex。

```text
$skill-installer 请从 https://github.com/Lynn07160419/shuorenhua-single-agent/tree/main/skills/shuorenhua 安装这个技能。
```

### 手动安装

1. 下载 [shuorenhua.zip](https://github.com/Lynn07160419/shuorenhua-single-agent/releases/latest/download/shuorenhua.zip) 并解压。
2. 把整个 `shuorenhua` 文件夹放进 `~/.agents/skills/`。检查入口路径是 `~/.agents/skills/shuorenhua/SKILL.md`，旁边有 `references/` 和 `LICENSE`。
3. 在 Codex 输入框输入 `$shuorenhua`。如果列表还没更新，重启 Codex 再试。

## 改动范围

| 希望怎么改 | 可以这样说 |
| --- | --- |
| 同意删除整句、合并或调序 | 允许调整结构，保留事实、立场和限定。 |
| 希望保留原有句段 | 保留结构，只在句内精简。整句删除另列建议。 |
| 需要逐句对应 | 只在原位改，不增删句子，不拆句、不并句。 |

默认交完整改稿。对于较长的中文公开稿，默认保留句段结构。需要调整论证顺序时请明说。引文、数字、代码和来源按[编辑边界](skills/shuorenhua/references/editing-guide.md)处理。技能不做事实核查，也不给文章打“AI 含量”分数。

## 来源与许可

本项目基于 [MrGeDiao/shuorenhua v2.5.1](https://github.com/MrGeDiao/shuorenhua/tree/e7c2b8670bd3e1988bfec199e861cebd87fc5e9c) 修订，由 [Lynn07160419](https://github.com/Lynn07160419) 独立维护，采用 [MIT 许可证](LICENSE)。本仓库的发布版本单独编号。

修订集中在[编辑规则](skills/shuorenhua/SKILL.md)与配套示例。改写时按语境区分泛泛的夸赞和有依据的评价，检查反驳有没有对象，核对设问前的铺垫。改完再单独读一遍，确认删掉开场白后，读者仍知道说的是哪件事、涉及谁、有哪些条件。
