# How to read the statements（main 任务的读法说明）

Read this once before your first batch. 做 `no_guide` 任务的评审请不要读这个文件。

## The convention

This is the paragraph that the systems under test also receive, word for word:

> How to read the statements: things change over time, later statements update earlier ones, and many statements only
> make sense relative to the situation at the time they were made ("X and Y swapped teams", "went back to the previous
> one", "moved to Z's team", "whoever has W", "team A was folded into team B", renames, relative budget changes). Not
> everything is told in the order it happened. A statement may carry its own date (a late note about an earlier day, or
> an advance notice for a later day): apply every change on the date it took effect and work through the changes in
> that order, not in the order they were mentioned. An indirect reference is resolved on the day the change takes
> effect. A statement that was later retracted, corrected or cancelled never happened. A change scheduled for a date
> after the question date has not happened yet.

参考译文：事情会随时间变化，后面的陈述会更新前面的；很多陈述只有放在它被说出时的情形里才有意义（“X 和 Y 换了团队”“回到之前的那个”“调到 Z
所在的团队”“持有 W 的那个人”“团队 A 并入团队 B”、改名、相对的预算变化）。并不是所有事情都按发生的顺序被告知。一条陈述可能带有自己的日期（补报更早某天的事，或预告以后某天的事）：
每个变化都按它**生效的日期**应用，并按生效日期的先后依次推演，而不是按被提到的先后。间接指代（例如“Harrier 的负责人”）在变化生效那天解析。后来被撤回、更正或取消的陈述等于没有发生。
预定在提问日期之后才生效的变化还没有发生。

## Two dates

The date in brackets is the day the user **said** the statement. Unless the statement says otherwise, that is also the
day it **took effect**. Five kinds of statement carry another date or withdraw an earlier one. The wording varies; the
examples below use names that occur in no item.

| Kind | Example | What to do |
|---|---|---|
| late report | `[2025-04-20] This one slipped through. It already took effect back on 2025-04-08: "Dora has gone back to the team they were on before."` | apply it on 2025-04-08, before everything that took effect after that day |
| advance notice | `[2025-04-20] Scheduled change, effective 2025-05-15 and not before then: "Kite and Comet have swapped owning teams."` | apply it on 2025-05-15; it has not happened if the question date is earlier |
| cancellation | `[2025-05-02] Update on the advance notice for 2025-05-15 that I gave you earlier, namely "Kite and Comet have swapped owning teams." It has been cancelled and will not take effect.` | the quoted change never happens |
| correction | `[2025-03-18] Correction: on 2025-03-10 I told you this: "Ben has picked up the scanner." I mixed things up. What actually happened that day is this: "Cleo has picked up the scanner."` | drop the wrong statement and apply the right one on 2025-03-10 |
| retraction | `[2025-03-18] I need to take something back. On 2025-03-10 I said: "Emil has moved over to Aster." That was wrong and nothing of the sort happened.` | the quoted change never happened |

## A worked example

Question date: 2025-03-25.

1. [2025-03-02] Ana has picked up the tablet.
2. [2025-03-05] Ben has picked up the scanner.
3. [2025-03-12] The tablet and the scanner changed hands: the two people holding them swapped devices with each other.
4. [2025-03-20] This one slipped through. It already took effect back on 2025-03-08: "The tablet is now with Cleo."

Question: Who is holding the scanner right now?

Put the changes in the order in which they took effect:

| Effective | Change | Tablet | Scanner |
|---|---|---|---|
| 03-02 | Ana picks up the tablet | Ana | |
| 03-05 | Ben picks up the scanner | Ana | Ben |
| 03-08 | the tablet goes to Cleo (said on 03-20) | Cleo | Ben |
| 03-12 | the two holders swap | Ben | Cleo |

Answer: **Cleo**. Reading the four statements in the order they were said would give Ana, which is wrong: on the day of
the swap the tablet was already with Cleo.

这道例题里，第 4 条是 3 月 20 日才说的，但它 3 月 8 日就生效了，所以要排在 3 月 12 日的交换之前。按生效日期推演，扫描仪最后在 Cleo 手里；
如果按说话的先后顺序读，会得到 Ana，这是错的。

## Practical advice

- For questions about one person, team, project or device, first collect the statements that mention it, then follow
  the indirect references ("the team that owns X", "the DRI of Y") to the other statements you need.
- For totals and lists (budgets, everyone on a floor, every member of a team) keep a small table on paper or in a
  spreadsheet and update it statement by statement in the order of the effective dates.
- Statements that have nothing to do with the question are part of the task. Most items contain many of them.
