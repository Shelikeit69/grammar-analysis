# 评测集

日期：2026-11-11，2026-11-12 按首次基线修订，2026-12-12 为原形释义加 3 条留出句和 6 个 gloss-excludes 检查。43 条虚构句，234 个检查项，放在 [`scripts/eval-cases.mjs`](../scripts/eval-cases.mjs)。用途是改提示词、换模型或换参数时，在同一批句子上前后对照，不用每次肉眼看结果。

## 先看限制

- **参考答案是草稿。** 由 AI 按 SYSTEM 现有约定起草，负责人和老师还没有逐条确认。确认前，分数只能用来比较「同一评测集上改动前后」，不能当成准确率对外说。
- 检查项只覆盖能自动判断的点（成分、原形、主干、从句范围和类型、时态组合、修饰指向等）。中文释义和说明文字写得好不好，还得人看。
- 7 条句子已出现在 SYSTEM 例句里（`inPrompt: true`），通过只说明没有倒退。
- 格式校验通过只说明数据可显示，不代表语法判断正确；本评测集检查的是后者，但受上面几条限制。

## 怎么跑

```
DEEPSEEK_API_KEY=… npm run ab:clauses -- --eval --runs 3
```

- 每句单独请求、不重做，和纠错统计（verification.md 2026-11-10）口径一致：格式校验没通过的那次，这一次的所有检查项都算未通过。
- `--runs 3` 是 120 次请求；不写 `--runs` 默认 5 次（200 次请求）。
- 加 `--ref <git ref>` 可以换成某个提交的 SYSTEM，用来做前后对照。
- 结果按检查类型和按句子各汇总一次，原始返回和 `summary.json` 存在 `ab-results/`（已 gitignore）。

## 检查类型

| 类型 | 检查什么 | 条数 |
|---|---|---:|
| role | 含这个词（组）的片段，成分标签对不对 | 67 |
| lemma | 谓语或系动词片段的原形 | 36 |
| tense | 时态 + 语态组合及顺序，逐字比较 | 35 |
| clause | 从句原文、类型，状语从句的小类 | 25 |
| clauseCount | 从句总数 | 16 |
| level | 主干（core）还是修饰（detail） | 14 |
| modifies | 修饰语指向的词 | 7 |
| split | 长从句有没有拆成多个片段 | 5 |
| separated | 分离短语动词的小品词有没有连回动词 | 4 |
| form | 定语 / 状语的结构类型 | 4 |
| gloss-excludes | 谓语释义里只写原形本身的意思，没有混入时态或情态 | 7 |

词组按完整单词、连续出现来匹配，所以把一个成分切成几段会被判为未通过。

## 需要你或老师拍板的 5 处

这些地方没有唯一答案，或者现有标签体系表达不了，目前不设检查。定下来后补检查项。

| 用例 | 句子 | 待定的问题 |
|---|---|---|
| n04 | The engineer explained that the old bridge could carry heavy trucks. | could carry 的时态名称怎么写。SYSTEM 自己有矛盾：should give、can shop for 记为一般现在时，could be funded 记为一般过去时。实测模型 3/3 记为一般现在时 |
| n09 | They have been waiting for the bus since seven o'clock. | wait for 算短语动词，还是 wait 加介词短语（目前两种原形都接受） |
| n11 | My father, an engineer who loves history, explained the plan. | 同位语标什么。现有 9 个成分标签里没有同位语，「被标为定语」算不算错要先定 |
| n14 | There are three apples on the table. | There 和 three apples 各标什么 |
| n19 | If you had told me earlier, I would have helped you. | 虚拟语气的时态名称怎么写 |

n24 fell asleep 已按 SYSTEM 现有写法设检查（2026-11-12）：系动词 fell（原形 fall）加表语 asleep。SYSTEM 把 fall 列为系动词，例子是 had fallen ill。这检查的是「输出是否符合 SYSTEM 的约定」，约定本身合不合适仍由你和老师判断。首次基线里模型 3 次给了 3 种分法，都不是系动词加表语。

## 首次基线和两处修订（2026-11-12）

首次基线见 [verification.md](verification.md) 2026-11-12 一节：596/642，格式失败 1/120。对照原始返回后，改了两处参考答案：

- n04：先前把 could carry 定为一般过去时，依据不够。SYSTEM 两处写法矛盾，退回待定，去掉时态检查。
- n23：去掉「won 的原形是 win」这项检查。that won the prize 只有 4 个词，按 SYSTEM 可以整个留在一个片段里，这时没有单独的谓语片段，原检查会把合规的输出判为未通过。

检查项因此从 216 个变为 214 个，和修订前的分数不能直接比较。

## 2026-12-12：原形释义 gloss-excludes（留出设计）

为路线图待做项「原形释义只写原形本身的意思，不混入时态或情态」加检查。实测出现过三种混入：将（时态「将待」「将停留」）、了/过（体「走了进来」）、应该（情态「应该给」）。

检查只看谓语/系动词片段的 `translation` 字段里有没有被排除的字，不判断释义整体是否贴切。规则挂在 `translation` 字段说明处（靠近 schema 顶部），不放进谓语/长从句规则中间——2026-12-12 第一版放在谓语规则中间，导致长从句不再拆开（见 verification.md），故改为短规则并前移。规则例句用 `will arrive → 到达`、`came back → 回来`、`should apologize → 道歉`，这些动词不在本评测集里，避免模型靠照抄例句得分。对应地，检查分两类，分开统计：

**留出（held-out）句**：谓语动词 `move`、`sit`、`tell`、`visit`、`walk` 都不在 SYSTEM 例句里，`inPrompt: false`。这几条才是「模型是否真的学会规则」的证据。

- n29 `will move`：不得含「将」「将要」。
- n30 `sat down`：不得含「了」「过」。
- n31 `should tell`：不得含「应该」「该」。
- n10 `can visit`：不得含「能」「可以」「会」（原有）。
- r10 `walked in`：不得含「了」「过」。

**提示词内（in-prompt）句**：句子本身是 SYSTEM 例句，只作对照，`inPrompt: true`。

- r07 `will stay`：不得含「将」「将要」。
- r03 `should give`：不得含「应该」。

同时在规则里说明：这些字若是动词本身词形的一部分（如 通过、度过、睡着、学会、经过）是正常的，只有当它们只表示时态、体或情态时才去掉，避免模型为规避而写出残缺释义。检查项从 214 增至 234（新增 3 条留出句及其检查、2 条 in-prompt gloss 检查），和此前分数不能直接比较。

## 维护

- 用户报来的句子改写成同结构的虚构句后再加进来，不直接复制原句。
- 改了检查项的含义或参考答案，在 PR 里写明，旧分数不再可比。
