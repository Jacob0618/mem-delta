# Mem-Delta 人工校验（human check of 120 questions）

English version below.

## 这是做什么的

Mem-Delta 的题目和标准答案都由程序生成：程序维护一个模拟的小世界（人、团队、项目、设备、预算），把每个变化写成用户对助手说的一句话，再从世界状态算出每道题的答案。
论文需要一项人工校验来回答两个问题：**只看用户说过的话，人能不能得到和程序一样的答案；有没有读法有歧义的题。**

我们从中等规模的 6 个 conversation 里各抽了 20 道题，共 120 道，按题型分层。每道题给出：

- 提问日期；
- 用户在相关 session 里说过的**全部**陈述，原话、原顺序，前面带那次 conversation 的日期（多数陈述与这道题无关，这是题目的一部分）；
- 问题，以及答案的格式。

评审要做的只有一件事：**只根据这些陈述回答问题**。标准答案不在这个仓库里，评分由负责人统一完成。结果会写进论文：人的正确率、两位评审之间的一致率，以及被指出有歧义或有问题的题。

## 需要完成的评审

120 道题分成 6 批，每批 20 道，各批的陈述总数大致相同。任务分两组：

- **main（必须完成）**：带读法说明（`main/guide.md`，和被测系统拿到的说明是同一段话）。每一批需要 **2 位评审各自独立完成**，共 12 份答卷。
- **no_guide（可选）**：同样的 120 道题，但只给一句任务说明，不给读法说明，用来看读法说明是否必要。每一批 1 位评审，共 6 份答卷。

| 任务 | 文件 | 题数 | 陈述条数 | 预计用时 | 评审 1 | 评审 2 |
|---|---|---|---|---|---|---|
| M1 | `main/batch_1.md` | 20 | 574 | 约 81 分钟 | 待认领 | 待认领 |
| M2 | `main/batch_2.md` | 20 | 547 | 约 78 分钟 | 待认领 | 待认领 |
| M3 | `main/batch_3.md` | 20 | 539 | 约 77 分钟 | 待认领 | 待认领 |
| M4 | `main/batch_4.md` | 20 | 539 | 约 77 分钟 | 待认领 | 待认领 |
| M5 | `main/batch_5.md` | 20 | 531 | 约 76 分钟 | 待认领 | 待认领 |
| M6 | `main/batch_6.md` | 20 | 551 | 约 78 分钟 | 待认领 | 待认领 |

| 任务 | 文件 | 题数 | 陈述条数 | 预计用时 | 评审 |
|---|---|---|---|---|---|
| N1 | `no_guide/batch_1.md` | 20 | 574 | 约 81 分钟 | 待认领 |
| N2 | `no_guide/batch_2.md` | 20 | 547 | 约 78 分钟 | 待认领 |
| N3 | `no_guide/batch_3.md` | 20 | 539 | 约 77 分钟 | 待认领 |
| N4 | `no_guide/batch_4.md` | 20 | 539 | 约 77 分钟 | 待认领 |
| N5 | `no_guide/batch_5.md` | 20 | 531 | 约 76 分钟 | 待认领 |
| N6 | `no_guide/batch_6.md` | 20 | 551 | 约 78 分钟 | 待认领 |

分配时请注意：

- 同一批题，同一个人只做一次（做过 main 的某一批，就不要再做 no_guide 的同一批，反过来也一样）。
- 做 no_guide 的人在做完自己全部的 no_guide 批次之前，不要打开 `main` 文件夹。最简单的安排是让没有参与 main 的人来做 no_guide。
- 一个人可以认领多批。

预计用时按“每题 0.6 分钟加每条陈述 0.12 分钟”粗估，只供排期参考，不限时。

## 怎么做

1. 向负责人认领批次，并领一个评审编号（例如 `R1`）。答卷文件名和内容里都只写这个编号，不写姓名。
2. 做 main 的评审先读一遍 [`main/guide.md`](main/guide.md)。
3. 打开你的批次文件（例如 `main/batch_3.md`，在 GitHub 网页上可以直接阅读，也可以下载）。逐题阅读陈述并作答。
4. 把答案填进同一文件夹里对应的 `answers_batch_3.csv`（用 Excel、WPS 或文本编辑器打开都可以），另存为 `answers_batch_3_R1.csv`。
5. 把填好的文件发给负责人。**不要**把答卷提交到这个公开仓库。
6. 两位评审都交卷之后，负责人会把答案不一致或与标准答案不同的题列出来，请你再看一次这些题，并说明是自己看漏了、陈述确实有两种读法，还是认为标准答案有问题。

## 规则

- 只使用题目里给出的陈述，不使用其他资料。
- **不要使用任何 AI 助手**（ChatGPT、Claude、Copilot 等），也不要写程序来求解。可以用纸笔、文本编辑器或表格手工记账，可以用查找功能。
- 独立完成。全部交卷之前不要和其他评审讨论具体题目。
- 不限时，可以分几次做完。请记一下每道题大致用了几分钟（估计值即可）。
- 每道题都有确定的答案是我们的设计目标，但请不要因此硬猜：认真推演之后仍然觉得陈述不足以确定答案，就写 `unknown`，并在备注里说明原因。

## 答卷怎么填

`answers_batch_k.csv` 每行一道题，共五列：

| 列 | 填什么 |
|---|---|
| `item` | 题号，已经填好，不要改 |
| `answer` | 你的答案，格式见下 |
| `confidence` | 3 = 有把握；2 = 比较有把握；1 = 不太确定 |
| `minutes` | 这道题大致用时（分钟） |
| `comment` | 备注：陈述有两种读法、缺信息、互相矛盾、题目表述不清等，请写明是第几条陈述 |

`answer` 的写法：

- **人、团队、项目、设备**：照陈述里的写法写名字。如果它改过名，写现在的名字。
- **数字**：只写整数，例如 `72`。预算以 K 为单位，楼层写楼层号。
- **列表**：把所有名字写在同一格里，用英文逗号隔开，例如 `Ingrid, Jamal, Greta`。列表必须完整，也不能多写。
- **短字符串**（例如宠物的名字、出生的城市）：照陈述里的写法写。
- 无法确定时写 `unknown`。

## 文件一览

```
human_eval/
  README.md                  本说明
  main/guide.md              读法说明和一道例题（只给 main 评审）
  main/batch_1.md … 6        题目，每批 20 道
  main/answers_batch_1.csv … 答卷模板
  no_guide/batch_1.md … 6    同样的题目，不带读法说明
  no_guide/answers_batch_1.csv …
```

---

# Human check of 120 Mem-Delta questions

## What this is

Questions and gold answers of Mem-Delta are produced by a program: it keeps a small simulated world (people, teams,
projects, devices, budgets), writes every change as one sentence that a user says to an assistant, and computes the
answer of each question from the state of the world. The paper needs a human check of two things: **whether people who
see only what the user said reach the answer of the program, and whether any question can be read in two ways.**

We sampled 20 questions from each of the six medium conversations, 120 in total, stratified by question type. An item
gives the question date, **every** statement the user made in the sessions that hold the evidence (verbatim, in the
order they were said, each with the date of its conversation; most of them have nothing to do with the question, which
is part of the task), the question, and the format of the answer.

A reviewer does one thing: **answer the question from the statements alone.** The gold answers are not in this
repository; scoring is done by the coordinator. The paper will report the accuracy of the reviewers, the agreement
between two reviewers, and the items that reviewers flagged.

## Reviews to be completed

The 120 items are split into six batches of 20 with about the same number of statements. There are two sets of tasks.

- **main (required)**: with the reading guide (`main/guide.md`, the same paragraph that the systems under test
  receive). Each batch is answered by **two reviewers independently**: 12 sheets.
- **no_guide (optional)**: the same 120 items with the one-sentence task only, to see whether the guide is needed.
  One reviewer per batch: 6 sheets.

The two tables in the Chinese part above list the tasks with their sizes; the last columns are for the reviewer codes.

When assigning: nobody answers the same batch twice, in either set. A reviewer of `no_guide` does not open the `main`
folder before finishing all of their `no_guide` batches; the simplest plan is to give `no_guide` to people who take no
part in `main`. One person may take several batches. The time estimates (0.6 minutes per item plus 0.12 minutes per
statement) are for planning only; there is no time limit.

## Steps

1. Ask the coordinator for your batches and a reviewer code such as `R1`. Use the code, not your name, in file names.
2. Reviewers of `main` read [`main/guide.md`](main/guide.md) once.
3. Open your batch file, for example `main/batch_3.md` (readable on the GitHub page, or download it), and answer item by item.
4. Fill `answers_batch_3.csv` from the same folder (Excel, WPS or a text editor) and save it as `answers_batch_3_R1.csv`.
5. Send the file to the coordinator. Do **not** commit answer sheets to this public repository.
6. When both reviewers of a batch are done, the coordinator lists the items on which the answers differ from each
   other or from the gold answer and asks you to look at those once more: was it a slip, do the statements allow two
   readings, or does the gold answer look wrong?

## Rules

- Use only the statements of the item.
- **No AI assistant** (ChatGPT, Claude, Copilot and the like) and no program that solves the item. Paper, a text
  editor, a spreadsheet for manual bookkeeping and the search function are fine.
- Work alone, and do not discuss items with other reviewers before everyone has handed in.
- No time limit; you may work in several sittings. Note roughly how many minutes each item took.
- Every item is meant to have one answer, but do not guess for that reason: if, after working through the statements,
  you find that they do not determine the answer, write `unknown` and say why in the comment.

## The answer sheet

One row per item, five columns: `item` (filled in, do not change), `answer`, `confidence` (3 = sure, 2 = fairly sure,
1 = not sure), `minutes` (rough time for the item) and `comment` (two readings, missing information, contradictions,
unclear wording; name the statement numbers).

How to write `answer`: a name as it is written in the statements (the current name if the thing was renamed); an
integer such as `72` (budgets are in K, floors are floor numbers); for a list, all names in one cell separated by
commas, complete and without extras; a short string as written in the statements; `unknown` if the statements do not
determine the answer.
