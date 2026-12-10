---
layout: post
title: "强模型下的 Harness 瘦身实录"
date: 2026-12-09 00:00:00 +0800
lang: zh-CN
categories: [Harness]
tags: [Harness, SDD, TDD, 中文]
description: "两道实际开发任务、八轮 RTK 与 CodeGraph 开关对照，配上可复用的短规格、测试、评审和业务验收做法。"
---

9 月写上一篇时，我最担心的是 AI 把一件小事越做越大。一个看起来改两行就能解决的问题，最后可能多出一套抽象，还顺手动了几处本来好好的代码。那时我把流程、检索、生成和执行各交给相应的工具，试着在这些地方把模型拉住。[9 月的 Harness 实践](/2026/09/07/Harness-Practice-With-OpenSpec-Superpowers-CodeGraph-RTK/)

这几个月用下来，我发现模型更能自己摸清代码、安排修改顺序，也更会从失败的测试里找线索。项目里还留着 Comet 配置，实际开发没有走 Comet 的阶段流程。需求清楚的小改动，我会先写几条能判断对错的规格，再让模型用测试把差异跑出来。对外行为还没谈拢时，先敲定约定，免得模型替大家做决定。

## SDD 留下几条说得清的约定

SDD 是规格驱动开发。这里用的是 **Codex 和 Markdown**。我把短规格直接写在任务里，长期有效的约定放进仓库现有的规格或文档。Codex 先看已有约定和测试，找出这次需要补的一段。给它下面这几行就能起步。

```text
先读已有规格和相关测试。开工前写一份短规格。
范围：这次要改变什么，哪些调用方会受影响？
保留：哪些现有行为继续成立？
验收：给出具体输入、预期响应和最终状态。
会改变对外行为的分歧，先写出来确认。
```

比如给「保存草稿」加上重复提交保护。只写「支持幂等」，模型很容易选一个看起来合理的解释。下面用单用户、顺序调用的内存示例说明，按请求编号识别重试，按正文原文判断内容是否相同。

- 一个请求编号第一次提交，创建一份草稿并返回草稿 ID。
- 同一编号、同一内容再次提交，返回原来的 ID，草稿仍只有一份。
- 同一编号换了内容再提交，报冲突，原草稿保持原样。

这几条里，最后一条最容易在需求里漏掉。漏掉后，有人会直接覆盖原稿，有人会返回旧 ID。当规格能说清楚这次允许哪种行为，模型就可以自己去找入口和仓库里现成的做法。如果约定已经有地方记录，就在那里补一句。要是以后还会有人依赖这个决定，我会把它留在团队找得到的规格或测试里。

## TDD 从一个真的失败开始

TDD 是测试驱动开发。项目里用 **Codex、`tdd` 技能和 Go 自带的 `go test`**。技能约束的是测试怎么写，实际红绿由测试运行器判定。我习惯让模型先证明它找对了问题。上面的例子里，首次保存本来就能成功。真正该失败的是「重试后还是同一份草稿」，以及「不同内容得报冲突」。如果这两条在原实现上已经通过，就要先看现有代码究竟做了什么，或者测试是否走错了入口。

同一组测试先跑在「每次都新建草稿」的版本上。首次提交通过，另外两条分别因为多建了一份草稿、没有报冲突而失败。补上按请求编号处理重试的逻辑后，我重新跑了三条测试。

| 场景 | 每次都新建草稿 | 补上重试处理后 |
| --- | --- | --- |
| 第一次提交，创建一份草稿 | 通过 | 通过 |
| 同编号同内容，返回原 ID，草稿仍只有一份 | 失败 | 通过 |
| 同编号不同内容，报冲突并保留原稿 | 失败 | 通过 |

<details>
<summary>展开 Python 示例</summary>
<p>保存为 <code>draft_demo.py</code>。先运行 <code>BEFORE=1 python3 draft_demo.py -v</code>，预期有两条失败。再运行 <code>python3 draft_demo.py -v</code>，预期三条通过。</p>
<pre><code class="language-python">import os
import unittest


class Drafts:
    def __init__(self):
        self.rows = []

    def save(self, key, text):
        self.rows.append((key, text))
        return len(self.rows)


class DraftsWithRetry(Drafts):
    def save(self, key, text):
        for draft_id, (saved_key, saved_text) in enumerate(self.rows, start=1):
            if saved_key == key:
                if saved_text != text:
                    raise ValueError(&quot;request key conflict&quot;)
                return draft_id
        return super().save(key, text)


class DraftContract(unittest.TestCase):
    def setUp(self):
        implementation = Drafts if os.getenv(&quot;BEFORE&quot;) == &quot;1&quot; else DraftsWithRetry
        self.drafts = implementation()

    def test_first_write_creates_one_draft(self):
        self.assertEqual(self.drafts.save(&quot;req-1&quot;, &quot;hello&quot;), 1)
        self.assertEqual(self.drafts.rows, [(&quot;req-1&quot;, &quot;hello&quot;)])

    def test_retry_returns_same_draft(self):
        first = self.drafts.save(&quot;req-1&quot;, &quot;hello&quot;)
        retry = self.drafts.save(&quot;req-1&quot;, &quot;hello&quot;)
        self.assertEqual((retry, self.drafts.rows), (first, [(&quot;req-1&quot;, &quot;hello&quot;)]))

    def test_conflicting_retry_preserves_original(self):
        self.drafts.save(&quot;req-1&quot;, &quot;hello&quot;)
        with self.assertRaisesRegex(ValueError, &quot;request key conflict&quot;):
            self.drafts.save(&quot;req-1&quot;, &quot;changed&quot;)
        self.assertEqual(self.drafts.rows, [(&quot;req-1&quot;, &quot;hello&quot;)])


if __name__ == &quot;__main__&quot;:
    unittest.main()</code></pre>
</details>

在 Go 项目里，把测试名和包路径换成自己的。先跑聚焦用例，看它是不是因预期的行为差异失败。改完实现后重跑同一条命令，再跑整个受影响的包。

```bash
rtk go test -count=1 -run '^TestName$' ./path/to/package
rtk go test -count=1 ./path/to/package
```

我在本项目复跑了一个聚焦测试入口，原始 `go test -json` 报了 5 条通过事件（包含父测试），失败和跳过都是 0。文章里的草稿示例用 Python 标准库 `unittest`，目的是让读者也能跑一遍红绿。

回归测试尽量走调用者平时用的入口，同时看返回值和最终状态。先确认红灯来自预期的行为差异，修完再跑原来的用例。需要整理实现时，整理后跑同一组用例，最后补跑受影响的现有测试。纯文案或格式改动照着相应的检查走。

## 评审拿规格对照完整 diff

我用 **Codex 和 Git** 评审。项目里的 `requesting-code-review` 技能把交给评审者的材料定得很简单：需求、改动范围、起止版本和验证证据。工作区里的改动先用 `rtk git status --short` 看范围，再打开完整差异。没跟踪的新文件需要另读。已提交的改动用 `git diff BASE...HEAD`，把 `BASE` 换成这次的起点。

```bash
rtk git status --short
git diff HEAD
git diff --check HEAD
```

`git diff --check` 只检查差异里的空白错误和冲突标记。行为评审时，我把短规格和 diff 交给 Codex，要求它按条核对验收条件，报告问题位置、触发场景、影响和缺少的测试。需要独立复核时，另开一个只读的评审会话，给它规格、diff 和实际测试结果。确认问题后先修，再复跑相关用例。

## 轻量流程在哪里会吃亏

**几句规格容易跟着会话丢。** 一次改动里大家都记得「同编号、不同内容要报冲突」。过几个星期，另一处入口开始复用这段逻辑，这个决定可能只剩下一行看不懂的断言。涉及公共接口、多人协作或跨会话的工作时，我会把取舍和验收条件写进仓库。有争议的语义先定下来，再让模型动手。

**测试写得快，也可能只验证了模型自己的理解。** 上面的内存例子用顺序调用就能全绿。两个进程如果同时查到「没有这条记录」，仍可能各写一份。真实任务里，我会用实际存储跑并发提交，再用同一个请求编号核对最终记录。要验证进程重启后还能重试，也得真的重启。哪些行为依赖实际环境，就把它写成现场待验项。

**少一道流程，也少了一次让别人发现问题的机会。** 小修可以由模型自己定位和复查。遇到数据迁移、权限、资金或难以回滚的变更，我还是会留独立复核和发布检查。验收需要对得上被测版本、要发的产物和实际运行的版本，否则一次绿灯很难说明现场发生了什么。

## 哪些 Skill 值得留在手边

需求已经讲清楚的小修，我从短规格和一个失败用例开始。碰到下面这些情况，再加相应的步骤。有公开上游的 Skill，表里给出源文件链接。步骤按本文的项目实践整理。换一个环境也可以直接把下面的模板交给编码助手，照着检查它交出来的证据。

| 遇到什么 | 用哪类 Skill | 做完留下什么 | 来源 |
| --- | --- | --- | --- |
| 刚接到任务，还没确定需要哪些步骤 | `using-superpowers` | 先选和任务有关的 Skill，再开始处理。 | [Superpowers](https://github.com/obra/superpowers/blob/main/skills/using-superpowers/SKILL.md) |
| 需求还有几种解释，选错会影响调用方 | `brainstorming` | 写清要改的行为、要保留的约定和需要确认的取舍。 | [Superpowers](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md) |
| 改动横跨模块，步骤之间有先后依赖 | `writing-plans`、`executing-plans` | 列出有顺序的小步和每步的验证。 | Superpowers 的[编写计划](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md)和[执行计划](https://github.com/obra/superpowers/blob/main/skills/executing-plans/SKILL.md) |
| 需要把当前变更与其他任务隔离 | `using-git-worktrees` | 用独立的工作树承接改动和验证。 | [Superpowers](https://github.com/obra/superpowers/blob/main/skills/using-git-worktrees/SKILL.md) |
| 故障原因不明，靠猜会越改越多 | `diagnosing-bugs` | 留下稳定复现的输入，记录哪个观察支持或推翻了哪个假设。根因明确后再补回归用例。 | 项目改编自 [Matt Pocock 的诊断 Skill](https://github.com/mattpocock/skills/blob/4ae2317ddb22b046e26455e4f9c9b3aaaf62212d/skills/engineering/diagnosing-bugs/SKILL.md) |
| 现有行为要改，验收条件已明确 | `tdd` | 一条因预期差异而失败的测试，最小修复，同一测试转绿的结果。 | 项目改编自 [Matt Pocock 的 TDD Skill](https://github.com/mattpocock/skills/blob/4ae2317ddb22b046e26455e4f9c9b3aaaf62212d/skills/engineering/tdd/SKILL.md) |
| 补丁需要另一个视角 | `requesting-code-review`、`receiving-code-review` | 给评审者短规格、起止版本、diff 和测试结果。收到意见后，用源码和用例核实，确认问题再修和复跑。 | Superpowers 的[发起评审](https://github.com/obra/superpowers/blob/main/skills/requesting-code-review/SKILL.md)和[处理评审意见](https://github.com/obra/superpowers/blob/main/skills/receiving-code-review/SKILL.md) |
| 改动涉及重试、并发或最终持久状态 | 本地业务验收技能 | 先列影响结果的输入类别和边界，用隔离数据跑会改变行为的交叉组合。用同一业务标识核对返回与落库，记录需要现场验证的条件。 | 项目自编，下文有可复用的验收做法 |
| 准备交付或合并 | `verification-before-completion` | 跑实际要交付的版本，把命令、结果和待验项一起交接。 | [Superpowers](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md) |

### 开工时贴给实现会话

把尖括号里的内容换成你手上的任务，给出一条真的能运行的验收命令。

```text
起点：<提交号；有未提交修改时附 diff 和新增文件>
规格：<要改的行为、要保留的约定>
验收：<场景、输入、预期返回、最终状态、可执行命令>

用现有测试复现，或先补一个回归用例。确认该用例确实运行，记录它为何失败。
做最小修复，重跑同一条命令，再跑受影响的回归。
交付时列出实际运行的命令、退出码、观察结果和待验项。
```

拿本文的草稿重试练手。把上面的示例保存为 `draft_demo.py`，选「同一编号、同一内容重试」当验收场景。预期是返回同一个 ID，最后只有一份草稿。分开运行下面两条命令，第一次看到这一条和冲突用例按预期失败，第二次看到三条测试都通过。

```bash
BEFORE=1 python3 draft_demo.py -v
python3 draft_demo.py -v
```

### 评审和验收怎么接手

需要独立评审时，另开一个只读会话，贴短规格、完整 diff、未跟踪的新文件和实际测试结果，再加这一句。

> 逐条对照规格。发现问题时给出代码位置、能触发它的输入、调用方会看到的结果，以及应该补哪条断言。

收到意见后，让实现者用源码或可复跑用例核实。还有持久状态、并发或恢复风险时，先把初次提交、同内容重试、内容冲突这些输入类别列齐，再挑会改变结果的交叉组合。草稿重试若支持跨进程写入，就用隔离的实际存储，让两个进程同时提交同一编号和内容，用该编号核对返回的 ID 和最终记录数。交接时把这条用例的被测版本、实际命令、结果和现场待验条件写下来。

## RTK 省的是命令输出

写这篇时，我回看了一周内的 7 个主会话。按工具调用参数里的标记去重，RTK 出现在 7 个会话里，CodeGraph 出现在 3 个，`go test` 和 `git diff` 各出现在 5 个。这里的单位是「会话里出现过」，一次会话里反复调用仍然只算一次。

下面两组对照都在**本项目同一工作区**执行。我记录了汇总数字，仓库和涉及内部实现的文件、符号沿用匿名写法。环境是 macOS arm64，RTK 1.3.0、CodeGraph 1.6.2、ripgrep 16.0.0。RTK 对照保持参数、检出和工作区状态一致，关闭颜色与分页，比较原命令和加 `rtk` 前缀后的标准输出。

| 命令 | 原始输出（字节） | RTK 输出（字节） | 下降 |
| --- | ---: | ---: | ---: |
| `git status` | 814 | 350 | 57.0% |
| `git status --short` | 280 | 279 | 0.4% |
| `git log -20` | 17,099 | 6,379 | 62.7% |
| `git log -20 --oneline --no-decorate` | 1,516 | 1,512 | 0.3% |
| `git diff --stat` | 355 | 355 | 0.0% |

在这组命令里，默认输出较长的两条省得最多。用了 `--short` 或 `--oneline`，加一层 RTK 只省了几个字节。工作区概况我常用 RTK。追失败日志或审查具体改动时，我会打开原始输出，保留能下判断的上下文。[RTK 文档](https://github.com/rtk-ai/rtk)

## CodeGraph 帮我少追两步，代价是输出可能更大

这次测了两个真实查询。一项要查一个函数的直接调用者。另一项要沿两个文件核对两段调用关系，读到三个函数的完整函数体。文本路线先用 `rg` 找位置，再按搜索结果读取所需源码片段。调用链这项只读相关函数体，避免拿整文件的字节数做对比。

| 要查什么 | 方法 | 命令数 | 标准输出（字节） | 中位耗时 |
| --- | --- | ---: | ---: | ---: |
| 直接调用者 | `rg -n` 文本命中 | 1 | 550 | 20.6 ms |
| 直接调用者 | `codegraph callers` | 1 | 291 | 164.3 ms |
| 跨文件调用链 | `rg` 加两次定点读源码 | 3 | 3,731 | 32.7 ms |
| 跨文件调用链 | `codegraph explore` | 1 | 18,990 | 390.2 ms |

- **查调用者时，图直接给出函数名。** 我逐个对照了 5 处调用点，它们分布在 3 个函数里。CodeGraph 找齐这 3 个函数，输出少了 47.1%。`rg` 给的是调用点，仍需要看每一处属于哪个函数。
- **追调用链时，图一次就带上了所需源码。** 我核对了 2 条调用边和 3 个完整函数体。命令从 3 条变成 1 条，但输出约是定点读取的 5.1 倍。已经知道位置时，直接读源码更快也更短。需要先找关系，再决定读哪里时，我会试 `explore`，用 `--max-files` 控制范围，最后回源码核对关键分支。

耗时包含 CLI 启动和捕获输出。每种路线预热一次，再跑 9 次取中位数，CodeGraph 使用已有索引。这里的命令数是运行的 CLI 条数，多条命令可以批处理。它和耗时都不能直接换算成模型交互轮数或整道任务的账单。[CodeGraph 文档](https://github.com/colbymchenry/codegraph)

### 把同一套测法用在自己的仓库

先选一个直接调用者问题和一条跨文件调用链，手工核对两种方法有没有取到所需事实。代码索引只建一次，已有索引时先跑 `codegraph status`。下面的脚本可以在仓库根目录运行，先把开头的符号、文件路径和精读行区间换成自己的。

```bash
codegraph init --yes
codegraph status
python3 /path/to/harness-measure.py
```

<details>
<summary>展开可复制的测量脚本</summary>
<pre><code class="language-python">import os
import re
from statistics import median
import subprocess
from time import perf_counter

# 换成自己仓库里的符号和文件。示例假设前三个函数分布在两个文件里。
symbol = &quot;TargetSymbol&quot;
definition = &quot;path/to/definition.go&quot;
chain = (&quot;EntrySymbol&quot;, &quot;MiddleSymbol&quot;, &quot;LeafSymbol&quot;)
read_first = [
    &quot;awk&quot;, r&#x27;(NR&gt;=12 &amp;&amp; NR&lt;=31) || (NR&gt;=40 &amp;&amp; NR&lt;=57) {printf &quot;%d\t%s\n&quot;, NR, $0}&#x27;,
    &quot;path/to/first.go&quot;,
]
read_second = [
    &quot;awk&quot;, r&#x27;NR&gt;=20 &amp;&amp; NR&lt;=38 {printf &quot;%d\t%s\n&quot;, NR, $0}&#x27;,
    &quot;path/to/second.go&quot;,
]

env = dict(os.environ, LC_ALL=&quot;C&quot;, NO_COLOR=&quot;1&quot;, TERM=&quot;dumb&quot;, GIT_PAGER=&quot;cat&quot;,
           GIT_CONFIG_GLOBAL=&quot;/dev/null&quot;, GIT_CONFIG_SYSTEM=&quot;/dev/null&quot;)


def run(commands):
    start = perf_counter()
    size = sum(len(subprocess.run(args, env=env, capture_output=True, check=True).stdout)
               for args in commands)
    return size, (perf_counter() - start) * 1000


for args in (
    [&quot;status&quot;], [&quot;status&quot;, &quot;--short&quot;], [&quot;log&quot;, &quot;-20&quot;],
    [&quot;log&quot;, &quot;-20&quot;, &quot;--oneline&quot;, &quot;--no-decorate&quot;], [&quot;diff&quot;, &quot;--stat&quot;],
):
    raw, _ = run([[&quot;git&quot;, *args]])
    filtered, _ = run([[&quot;rtk&quot;, &quot;git&quot;, *args]])
    reduction = f&quot;{100 * (raw - filtered) / raw:.1f}%&quot; if raw else &quot;n/a&quot;
    print(&quot;git&quot;, *args, f&quot;{raw} B -&gt; {filtered} B [{reduction}]&quot;)


def search(symbols):
    pattern = r&quot;\b(&quot; + &quot;|&quot;.join(map(re.escape, symbols)) + r&quot;)\(&quot;
    return [&quot;rg&quot;, &quot;-n&quot;, &quot;-g&quot;, &quot;*.go&quot;, pattern, &quot;.&quot;]


for label, commands in (
    (&quot;rg references&quot;, [search([symbol])]),
    (&quot;CodeGraph callers&quot;, [[&quot;codegraph&quot;, &quot;callers&quot;, symbol, &quot;--file&quot;, definition]]),
    (&quot;rg and two excerpt reads&quot;, [search(chain), read_first, read_second]),
    (&quot;CodeGraph explore&quot;, [[&quot;codegraph&quot;, &quot;explore&quot;, &quot; &quot;.join(chain), &quot;--max-files&quot;, &quot;2&quot;]]),
):
    run(commands)
    measurements = [run(commands) for _ in range(9)]
    sizes, times = zip(*measurements)
    print(f&quot;{label}: {len(commands)} commands, {median(sizes)} B, {median(times):.1f} ms&quot;)</code></pre>
</details>

## 同两道题，四种工具设置各跑一次

上一节量的是一次命令。为了看一整道开发任务，我从本项目挑了两次已经修过的回归，把修复前的源码各做成四份隔离检出。一道题涉及结果归类，另一道涉及日志轮转。每道题的四份检出用同一份源码、题面、Go 缓存和验收。文章里的 A、B 只标记任务，实际代码和历史提交信息留在项目内。

四种组合是两项都关、只开 RTK、只开 CodeGraph、两项都开。每轮使用全新的 Codex CLI 0.166.0 会话，模型固定 GPT‑6.2 Sol，推理强度 medium。八轮串行执行，任务 B 的设置顺序与任务 A 相反。这里的开关是会话里的使用策略。RTK 开启时用显式前缀，CodeGraph 开启时先用已建好的索引定位。关闭时走原生命令和文本检索。回放结束后，我逐轮核对了命令日志里的实际使用。索引预建、检出准备和依赖预热在计时前完成，表里的耗时对应已有索引和预热依赖的环境。

- **工具调用次数**取自 `codex exec --json` 的已结束工具事件。本次计到的是命令和文件编辑，失败的命令也算。一个工具调用里可以合跑多条命令。
- **总耗时**从启动该轮 Codex 到外部验收结束，包含模型等待、定位、修改、测试和最后的独立检查。
- **验收**用会话外的固定 Go 回归用例检查补丁，再核对改动范围、是否补了测试，以及 Git 差异检查结果。先用修复前版本和参考修复确认用例能区分有无修复。会话还需要正常交付，模型自己说「测试通过」无法代替这一步。

| 工具设置 | 工具调用合计 | 总耗时合计 | 验收通过 |
| --- | ---: | ---: | ---: |
| 都关 | 26 | 152.6 秒 | 2 / 2 |
| 仅 RTK | 37 | 189.1 秒 | 2 / 2 |
| 仅 CodeGraph | 28 | 163.5 秒 | 2 / 2 |
| 都开 | 30 | 150.2 秒 | 2 / 2 |

下表列出每一轮，便于看合计有没有被某一道题左右。

| 任务 | 工具设置 | 工具调用 | 总耗时 | 验收 |
| --- | --- | ---: | ---: | --- |
| A | 都关 | 16 | 47.6 秒 | 通过 |
| A | 仅 RTK | 13 | 40.2 秒 | 通过 |
| A | 仅 CodeGraph | 12 | 48.4 秒 | 通过 |
| A | 都开 | 17 | 55.1 秒 | 通过 |
| B | 都关 | 10 | 105.1 秒 | 通过 |
| B | 仅 RTK | 24 | 148.9 秒 | 通过 |
| B | 仅 CodeGraph | 16 | 115.0 秒 | 通过 |
| B | 都开 | 13 | 95.1 秒 | 通过 |

先分题看。相对于两项都关，双开在 A 上多 1 次调用、多用 7.5 秒，在 B 上多 3 次调用、少用 9.9 秒。两个方向抵消后，双开的合计耗时少了约 2.4 秒，调用多了 4 次。合计按每轮未舍入的耗时计算。

同一道题在每种设置下只有一次记录。2.4 秒就是这两题这一次加起来的差值，重复运行的波动大小还未知。模型的探索路径、命令怎么合跑、云端等待都会影响统计。八轮都满足了这次的回归和范围检查。比较验收通过率还需要更多任务和重复运行。我自己仍按卡点选工具。已经知道改哪里，就直接读代码和跑测试。卡在调用链时，再用图找入口。

想在自己的项目照做，可以从近期已修好的任务里挑几道，冻结修复前的版本和题面，把验收留给会话外的同一组测试。每题每种设置重复跑几次，轮换先后顺序，保留失败记录。先看同一道题的耗时中位数和波动范围，再看跨题是否有一致方向。关心首次接入成本时，把索引建立时间另记一列。若要再算费用，把模型用量和人工介入也一起记下来。[前文对任务成本的讨论](/2026/09/14/coding-agent-cost/)

现在接到新任务，我最愿意先花时间的地方，是把正确结果说清楚。像草稿重试这种改动，三句规格和一次红绿循环就能把讨论落在具体行为上。如果还有并发、恢复或上线风险，省下的流程时间就花在把这些场景跑一遍。
