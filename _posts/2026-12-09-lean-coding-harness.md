---
layout: post
title: "强模型下的 Harness 瘦身实录"
date: 2026-12-09 00:00:00 +0800
lang: zh-CN
categories: [Harness]
tags: [Harness, SDD, TDD, 中文]
description: "Comet 配置还在，开发已经改用短规格和小步测试。用一个重复提交的例子说明简化版 SDD、TDD 怎么做，以及哪些改动需要更完整的验证。"
---

9 月写上一篇时，我最担心的是 AI 把一件小事越做越大。一个看起来改两行就能解决的问题，最后可能多出一套抽象，还顺手动了几处本来好好的代码。那时我把流程、检索、生成和执行各交给相应的工具，试着在这些地方把模型拉住。[9 月的 Harness 实践](/2026/09/07/Harness-Practice-With-OpenSpec-Superpowers-CodeGraph-RTK/)

这几个月用下来，我发现模型更能自己摸清代码、安排修改顺序，也更会从失败的测试里找线索。项目里还留着 Comet 配置，实际开发没有走 Comet 的阶段流程。需求清楚的小改动，我会先写几条能判断对错的规格，再让模型用测试把差异跑出来。对外行为还没谈拢时，先敲定约定，免得模型替大家做决定。

## SDD 留下几条说得清的约定

SDD 是规格驱动开发。我现在写一份短规格，会写清楚这次改哪里、哪些行为要保留、怎么验收。如果现有规格已经说清楚了，我就引用它，只补这次的变化。

比如给「保存草稿」加上重复提交保护。只写「支持幂等」，模型很容易选一个看起来合理的解释。下面用单用户、顺序调用的内存示例说明，按请求编号识别重试，按正文原文判断内容是否相同。

- 一个请求编号第一次提交，创建一份草稿并返回草稿 ID。
- 同一编号、同一内容再次提交，返回原来的 ID，草稿仍只有一份。
- 同一编号换了内容再提交，报冲突，原草稿保持原样。

这几条里，最后一条最容易在需求里漏掉。漏掉后，有人会直接覆盖原稿，有人会返回旧 ID。当规格能说清楚这次允许哪种行为，模型就可以自己去找入口和仓库里现成的做法。如果约定已经有地方记录，就在那里补一句。要是以后还会有人依赖这个决定，我会把它留在团队找得到的规格或测试里。

## TDD 从一个真的失败开始

TDD 是测试驱动开发。我习惯让模型先证明它找对了问题。上面的例子里，首次保存本来就能成功。真正该失败的是「重试后还是同一份草稿」，以及「不同内容得报冲突」。如果这两条在原实现上已经通过，就要先看现有代码究竟做了什么，或者测试是否走错了入口。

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

回归测试尽量走调用者平时用的入口，同时看返回值和最终状态。先确认红灯来自预期的行为差异，修完再跑原来的用例。需要整理实现时，整理后跑同一组用例，最后补跑受影响的现有测试。纯文案或格式改动照着相应的检查走。

## 轻量流程在哪里会吃亏

**几句规格容易跟着会话丢。** 一次改动里大家都记得「同编号、不同内容要报冲突」。过几个星期，另一处入口开始复用这段逻辑，这个决定可能只剩下一行看不懂的断言。涉及公共接口、多人协作或跨会话的工作时，我会把取舍和验收条件写进仓库。有争议的语义先定下来，再让模型动手。

**测试写得快，也可能只验证了模型自己的理解。** 上面的内存例子用顺序调用就能全绿。两个进程如果同时查到「没有这条记录」，仍可能各写一份。真实任务里，我会用实际存储跑并发提交，再用同一个请求编号核对最终记录。要验证进程重启后还能重试，也得真的重启。哪些行为依赖实际环境，就把它写成现场待验项。

**少一道流程，也少了一次让别人发现问题的机会。** 小修可以由模型自己定位和复查。遇到数据迁移、权限、资金或难以回滚的变更，我还是会留独立复核和发布检查。验收需要对得上被测版本、要发的产物和实际运行的版本，否则一次绿灯很难说明现场发生了什么。

## 工具留下来，按遇到的问题调用

写这篇时，我回看了一周内的 7 个主会话。按工具调用参数里的标记统计，RTK 出现在 7 个会话里，CodeGraph 出现在 3 个。同一个会话里重复调用只计一次。命令经常要跑，跨模块找调用链时才需要查图。

具体能省多少，要看命令。我在同一工作区保持参数一致，关闭分页和颜色，再对照原命令和加 `rtk` 前缀后的标准输出字节数。这个样本里，`git status` 的输出少了 57.0%，`git log -20` 少了 62.7%，`git status --short` 的差异不到 1%。这些数值会随提交历史和工作区变化。临时看看工作区，摘要往往够用。追一个失败测试时，我会翻完整输出，免得漏掉真正的失败原因。

这组数字只量了工具使用和输出长度。要衡量整道任务的成本，可以拿同一批任务和同一套验收条件，先固定模型比较两种流程，再固定流程比较不同模型，记录完成率、返工、人工介入和总成本。[前文对任务成本的讨论](/2026/09/14/coding-agent-cost/)

现在接到新任务，我最愿意先花时间的地方，是把正确结果说清楚。像草稿重试这种改动，三句规格和一次红绿循环就能把讨论落在具体行为上。如果还有并发、恢复或上线风险，省下的流程时间就花在把这些场景跑一遍。
