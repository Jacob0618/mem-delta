# Mem-Delta

**Mem-Delta: Benchmarking Write-Time Memory in Long Conversations Where Retrieval Falls Short** (anonymous draft, ACL format)

- [`mem-delta.pdf`](mem-delta.pdf) is the current version (2027-01-02; 27 pages, main text on pages 1–8).
- [`compare_20270102/`](compare_20270102/) holds four images from the first upload of 2027-01-02, which offered the figures in two sets of hues.
- [`human_eval/`](human_eval/) holds a human check of 120 sampled questions that is still to be done: instructions for reviewers, the items in six batches and the answer sheets. Gold answers are not in it.
- Apart from that the repository holds the PDF only. The generator, the datasets and the run files will be released with the paper.

English | [中文](#中文说明)

## What changed in the 2027-01-02 version

This revision changes colours and the first column of three tables. No experiment was added and no number changed. The text and the numbering are the same. The PDF was uploaded twice on that day; the last item says what the second upload changed.

- **Tables.** The tint under an accuracy is blue; it was green. Bold still marks the best system above the reference rows. Tables 1 and 4 name the family of a system in a tinted first column, in bold at mid-height of its rows, and a thin rule without white space parts the families; the name used to stand in italics in the first row of its family. The event-sourced memory is named in bold. The last column of both tables has the head "Second" over "All". Table 3 names its three groups of question types in the same way, with the name turned on its side; each group used to take a row of its own.
- **Hues of the figures.** The event log and the state made from it are crimson; they were teal. Where both are lines the log is dashed with open marks. Write-time memory with generic prompts is bronze and was plum, Observational Memory is mint in Figures 3c and 4 and was ochre, every system of Figure 12 takes the hue of its family, and the correct answers of Figure 9b are blue. Figures 1 and 2 follow: the picture, the bubble and the bar of the event-sourced memory are crimson, those of the recursive summary bronze. The matrix of Figure 8 wears the blue of the tables.
- **Pages.** Table 3 is two lines of text shorter, so the text on pages 15 to 20 stands one or two lines higher, and Table 5 has a wider row pitch. The main text, the figures and pages 21 to 27 are where they were.
- **Second upload.** The first upload of 2027-01-02 held the paper twice: `mem-delta.pdf` in the teal hues of the version before and `mem-delta-warm.pdf` in the crimson ones, which were kept. Compared with that second file, this upload redraws Table 3 as described above and widens the rows of Table 5; nothing else differs. The images in `compare_20270102/`, with titles in Chinese, date from the first upload. `compare_table1.png`: Table 1 as it was, as it is, and three other ways of drawing it (white space between the families, vertical rules, the best cell on rose). `compare_hue_main_figures.png`: Figures 3, 5 and 4 in the two sets of hues. `compare_hue_fig2.png`: the lower half of Figure 2 in both. `page7_teal_vs_warm.png`: page 7 of the two files side by side.

## What changed in the 2027-01-01 version

This revision restyles the tables and redraws the data figures. No experiment was added and no number changed. Figures 1 and 2 are the same. The text is the same apart from captions, the numbers in cross-references and one word in Appendix D ("eleven systems", because Figure 8 gained a row). The PDF was uploaded twice on that day; the last item says what the second upload changed.

- **Tables.** The head has no fill and no vertical rules, and a short rule stands under every head that spans columns. Every accuracy stands on a tint that follows its value, and intervals are set in small grey type. Bold now marks the best system above the reference rows in every accuracy column; it used to mark the best system that reads at most 4K tokens. In Table 1 the bold numbers are therefore those of the name filter, of the full conversation and MemoryOS on recall, and of Mem0@300 on composition. Table 7 names its blocks, and Table 9 sets a change in bold when its interval excludes zero. Table 3 has a row for each group of question types and writes its heads out. Table 5 sets the three accuracies side by side, the share of "unknown" answers apart, and its rows in three blocks.
- **One look for the data figures.** A panel is white with a thin frame and a light grid. A bar is outlined in a deep tone of its own hue, keys have no frame, and the type is the sans face of Figures 1 and 2.
- **Figure 3.** In panel (a) the line of Mem-Delta is blue, the colour of the RAG pipeline in the other two panels, so coral stands for Mem0 only. Panel (c) takes the full height of the figure. It no longer draws the step of the best other system and the gap to it; six further memory systems are grey dots.
- **Figure 4.** It drew six systems as lines over the ten question types. It is now grouped bars in two rows, with a last panel for all questions; the five baselines are soft tints and the event-sourced memory its full tone. The legend no longer carries the overall accuracy.
- **Figure 5.** A bar has the hue of the family of its system, as named in the key above the panels. The light bar of a pair is the second condition, and the two conditions are written inside the last pair of bars. The change above a pair is bold when its interval excludes zero; it used to be coloured.
- **Appendix D.** Figure 7 uses one hue per family and has a key. Figure 8 is one matrix: the question types, the sensitivity labels, which were lines, and all questions; it has eleven systems, with the overwritten state new in (a) and Observational Memory, Mem0@300 and the full conversation new in (b). Figure 9a stands in four blocks with a key for its two kinds of dot, and Figure 9b uses the short names of 9a. Figure 10 is the report-order control alone, and its key has a row per condition. The four renderings of one world, which were its panel (c), are the new Figure 12: points with intervals, one slot per system. Figure 11 uses one hue per family and draws the cost per system as points. Figure 13, which was Figure 12, has one key with a row per backbone; panels (a) and (b) carry the values.
- **Numbering.** Figures of the 2026-12-28 version → this version: 1–9 and 11 unchanged, 10a and 10b → 10, 10c → 12, 12 → 13. The tables keep their numbers. The paper has 10 tables and 13 figures on 27 pages.
- **Second upload.** Compared with the first upload of 2027-01-01: the look of the data figures described above (the first upload had tinted panels with a dark frame, bars with a dark outline, keys in a frame and Times); Figure 4 as grouped bars (a dot plot with a row per question type); the blue line in Figure 3a; the keys of Figures 10 and 13 (the conditions stood inside bars); Figure 12 as points (lines); Figure 11b as points (bars on a logarithmic axis); Tables 3 and 5. The text and the numbering are the same.

## What changed in the 2026-12-28 version

This revision redraws the data figures and turns most tables of Appendix D into figures. No experiment was added and no number changed. Figures 1 and 2 are the same. Outside Appendix D the text is the same, apart from the captions of Figures 4 and 5 and the numbers in cross-references. Figure numbers in this section are those of the 2026-12-28 version; the section above maps them to the current PDF.

- **One look for the data figures.** A panel has a pale ground, a dashed grid and a dark frame. A series is a thick line with its own marker shape and a band for the 95% interval, and its name or value is written at the end of the line in the same colour. A comparison of two conditions is a pair of bars, one solid and one hatched, with the change written above the pair.
- **Figures 3 to 5.** Figure 3 keeps its content. Figure 4 was a heat map and now draws six systems as lines over the ten question types; the heat map is Figure 8a in the appendix. Figure 5 keeps its three comparisons and draws each as pairs of bars, where it had interval plots.
- **Appendix D.** Eleven tables became six figures. The paper now has 10 tables (21 before) and 12 figures (7 before) on the same 27 pages.

  | Figure | Content | Replaces (numbers of the 2026-12-25 version) |
  |---|---|---|
  | 7 | accuracy on each medium world | Table 5, Figure 7a |
  | 8 | accuracy by question type (a) and by sensitivity label (b) | Tables 6 and 10 |
  | 9 | paired differences with intervals (a), what the wrong answers are (b) | Tables 7 and 9 |
  | 10 | worlds as released and with every report told in order (a, b), one world rendered four ways (c) | Tables 11 and 13 |
  | 11 | estimated API cost: write cost against accuracy (a), cost per system (b) | Table 12, Figure 7b |
  | 12 | the RAG pipeline on five benchmarks (a), MEME by task (b), LoCoMo and LongMemEval-S by question type (c, d) | Tables 16, 17 and 21 |

- **Tables that stay in Appendix D.** All systems, the controls on the answer prompt, the large tier, the second backbone, and the three tables behind Figures 3 and 5: evidence spread, mention distractors and questions inside the conversation.
- **Less detail in some panels.** Figure 7 tells the first three worlds from the later three and does not name a single world. Figures 8a and 12 print whole numbers, and some panels leave the values to the axis. Figures 9a and 11b print every value. The exact values come with the run files.
- **Appendix A.** The paragraph "Coverage of the tables" is now "Coverage of the tables and figures" and points to the new figures.
- **Numbering.** Tables of the 2026-12-25 version → this version: 1–4 unchanged, 8 → 5, 14 → 6, 15 → 7, 18 → 8, 19 → 9, 20 → 10; the other eleven are the figures listed above. Figures 1–6 keep their numbers.

## What changed in the 2026-12-13 version

This revision changes the presentation only. No experiment was added and no number changed. The PDF was uploaded three times on that day, and the last two items list what the second and the third upload changed. Table and figure numbers in this section are those of the versions from 2026-12-13 to 2026-12-25; the two sections above map them to the current PDF.

- **Abstract and introduction.** Both now go from the background and recent work to two limitations of current benchmarks, then to the two matching design points of Mem-Delta and the results. The introduction poses the research question, carries an illustration (a shoebox of receipts against a bookkeeper's ledger) and ends with three contributions.
- **Figures.** Figure 1 is new: three abridged dialogues, one each from LoCoMo, LongMemEval and Mem-Delta. In the Mem-Delta dialogue the same question is asked before and after a late report, and its gold answer changes; the answers of three systems stand below it. Figure 2 is new: an overview of the benchmark, from the simulator to the score, with the two clocks and their equations. Figure 3 is new and has three panels: the accuracy of one RAG pipeline on three benchmarks by the number of sessions that hold the evidence, the same split for systems on Mem-Delta, and accuracy against context size, which was Figure 2 of the 2026-12-07 version. Figure 4 is new: accuracy by question type as a heat map. Figure 5 is new and plots three paired comparisons: worlds with and without mention distractors, the same question before and after a back-dated statement, and the medium against the large tier. The excerpt of a conversation is now Figure 6 in Appendix B. Figure 7 in Appendix D is new: accuracy per world, and write cost against accuracy. All figures and tables share one palette.
- **Task formulation.** Section 3.1 is new and states the task in four equations: the state as a replay in the order of the effective dates, the reports known at a question point, the gold answer, and the memory under test.
- **Experiments.** Section 4 has four parts: setup, main results, an ablation of the write step, and further analysis. Each paragraph opens with its finding. Numbers that stand in a table are no longer repeated in the text.
- **Tables.** All tables share one style and carry no superscript marks. A paragraph in Appendix A, "Coverage of the tables", says which rows cover fewer worlds and which cells reuse a memory that the main backbone built. Table 1 keeps 23 rows, and Table 4 in the appendix lists all 31. Table 2 is the ablation of the write step: a row adds one operation to the row above it or takes the log away, and one column gives the order-sensitive questions. Table 10, accuracy by sensitivity label, is new. The large tier is Table 14 in Appendix D, and Figure 5c shows it against the medium tier.
- **Terms.** The model that answers is now called the answer LLM; earlier versions said reader. A number after @ is the number of retrieved items, as in RAG@12.
- **Limitations.** The paper has a short Limitations section and an Ethics Statement. The full list of caveats and disclosures is Appendix A, "Extended Limitations and Disclosures".
- **Numbering.** Tables of the 2026-12-07 version → this version: 1 → 1, 2 → 16, 3 → 2, 4 → 3, 5–9 unchanged, 10 → 12, 11 unchanged, 12 → 13, 13 → 14, 14 → 15, 15 → 17, 16–19 → 18–21. Tables 4 and 10 are new. Figures: 1 → 6, 2 → 3c.
- **Second upload.** Compared with the first upload of 2026-12-13: Figures 1 and 2 were redrawn, and Figure 1 no longer has data panels; Figures 3, 4 and 7 and panel c of Figure 5 are new; Section 4 no longer names research questions; what the superscript marks of the tables said now stands in Appendix A; the large-tier table moved from the main text to Appendix D; six sentences of Section 4 were shortened. Tables of the first upload → this version: 1–2 unchanged, 3 → 14, 4–14 → 3–13, 15–21 unchanged. Figures: 3 → 3c, 4 → 5a and 5b, 5 → 6.
- **Third upload.** Compared with the second upload: the people in Figures 1 and 2 are drawn as cartoon heads and the systems as robot heads; Figure 2 is one connected drawing without numbered panels, and its caption no longer counts them; all figures and tables use a warmer palette. The text, the numbers and the numbering of tables and figures are the same.
- **2026-12-14.** In Figure 2 the three kinds of memory are white cards with a coloured bar at the left. Nothing else changed.
- **2026-12-22.** Figures again; the numbers in the tables are the same. Figure 2 is redrawn around one example: the conversation on a time line, its events on their effective dates, and a replay network at two question points, in which a coloured path is a device passing between its holders and the blue path ends at the gold answer. Figure 3 gives the share of the questions under the axis, splits the evidence spread on Mem-Delta into seven bins with 95% bands, and marks in panel c the best accuracy that a system other than the event log and the state reaches up to a context size. Figure 4 shows the overall accuracy with its interval beside the matrix. Figure 5, now titled "Three stress tests", draws each change with its 95% interval and colours it only when the interval excludes zero. With the finer bins, one sentence of Section 4.2 changed: the event-sourced memory stays above 90% however far the evidence is spread (the four coarser bins gave 94%).
- **2026-12-22, second upload.** Figure 2 only. Its middle part is now an event hypergraph: an entity is a round icon, an event a dark square at its effective date that joins the entities it changes, and a dotted arrow leads from the sentence that reports the event to its square. The right part shows, on one card per question point, the holders of each device after the known events are replayed; the ringed holder is the gold answer. The caption follows.
- **2026-12-24.** Figure 2 only, redrawn on a white ground: three framed panels (the conversation, the event log with its graph, the replay at two question points) above an unframed row with the question, the answers of three kinds of memory and the score. The scatter of report date against effective date left the figure; its counts stand in one line of the centre panel. The caption follows; text and numbers are unchanged.
- **2026-12-24, second upload.** Figures 1 and 2. The people of the example are drawn as round portraits, and their names are set in plain bold; only the two devices keep a colour. Figure 2 gains small strips: one cell per turn of a session (gold where the turn carries a fact sentence), one cell per session in between, and one cell per two events of the world. Each record of the event log carries its kind. Text and numbers are unchanged.
- **2026-12-24, third upload.** Figure 2 only. The records of the event log show what moved as small pictures and the delay of each report as a bar; the first record now shows that it corrects an earlier wrong report. In the graph the two devices and the project are pictures, each device lists its events as a strip, and a highlighted band marks the path from the question to its answer at the second question point. The events of the world are counted in the five kinds of the appendix (180 on time, 19 late, 18 in advance, 5 corrected, 4 pending), next to 16 retracted reports; the earlier figure had merged them into three groups. The lower row adds the two gold answers, one cell per session read so far, the rounds that retrieval returns for this question (they hold two of the four sentences), a fragment of each stored explanation, and the accuracy of the three systems on all 612 questions beside their answers to this one. The caption follows; text and numbers are unchanged.
- **2026-12-24, fourth upload.** Figures 1 and 2. The three kinds of memory are drawn as small pictures in place of the small robot heads: a page under a magnifier for retrieval, a note pad with a pencil for a text that is rewritten, a ledger for the event log. Ticks and crosses are set as plain typographic marks next to each answer. Text and numbers are unchanged.
- **2026-12-24, fifth upload.** Figure 2 only: fewer small labels. A thing is said once: the strips between sessions are named at the first one only, a record of the event log says when it was told only if that is another day than its effective date, and the dates stand on the records and no longer in the replay list of the lower row. A legend entry, a note under a formula and a few repeated dates are gone as well. Text and numbers are unchanged.
- **2026-12-25.** Figure 2 only: three more small labels are simplified. The footer of the score box and the column head over the answers are gone. The count of events by kind is reduced to one line (226 events, 46 told early or late) over a strip with one cell per event in the order of the effective dates; the appendix gives the counts by kind. Text and numbers are unchanged.

## What changed in the 2026-12-07 version

That revision followed up on three points raised in feedback on the draft of 2026-12-01:

1. the introduction summarised earlier benchmarks incorrectly;
2. a system might pick out the fact sentences by their vocabulary;
3. the experiments did not separate *when* the state is organised from *what* is done with the stored statements.

It added one analysis of existing results and four experiments, all with the backbone and the scoring of the main results. Numbers are accuracy in %. Intervals are 95% intervals from a bootstrap that resamples worlds and then questions. Section, table and figure numbers below refer to the current PDF.

### 1. Earlier benchmarks: corrected, and replaced by a measurement

The draft of 2026-12-01 said that earlier benchmarks write the dialogue first and then ask questions whose answers sit in one or two turns. This is wrong for LongMemEval, which starts from the question, splits its answer into evidence statements and builds a session around each one (Section 3.2 of that paper); 64.8% of its questions have evidence in two or more sessions. The statement is gone from the abstract, the introduction and Section 3, and the related work now describes how LongMemEval is built.

The motivation now rests on a measurement (Introduction, Figure 3a, Table 8): the accuracy of one RAG pipeline with about 3K tokens of context, by the number of sessions that hold the evidence of a question.

| Sessions that hold the evidence | 1 | 2 | 3 | 4 or more | Questions that need 3 or more |
|---|---|---|---|---|---|
| LoCoMo | 90.6 | 75.8 | 73.1 | 59.3 | 8.2% |
| LongMemEval-S | 90.3 | 77.6 | 43.9 | 21.2 | 14.8% |
| Mem-Delta | 93.5 | 27.4 | 23.1 | 7.8 | 67.2% |

The evidence of a Mem-Delta question lies in a median of four sessions. Spread is not the whole difference: with two evidence sessions, the retrieved chunks contain all the evidence for 86.8% of the LongMemEval-S questions and 9.7% of Mem-Delta's, because one of the statements often does not name the entity asked about.

### 2. Can the fact sentences be found by their words?

In the released worlds they can: no other sentence names an entity of the world. Two experiments measure what follows from this (Sections 4.2 and 4.4; Tables 1, 2 and 9; Figure 5a).

**A name filter, read whole** (six worlds, 612 questions; no model at write time). Keep every user sentence that contains a name, a floor, an amount or a date, and give all of them to the answer LLM in the order in which they were said.

| | Accuracy | Tokens per question |
|---|---|---|
| Sentence index, top-150 | 52.1 | 3.5K |
| Name filter, names recognised from the conversation alone | 77.6 | 7.8K |
| Name filter, name list of the world | 79.7 | 6.4K |
| Mem0, top-300 | 77.8 | 9.9K |
| Full conversation in context | 78.6 | 495K |
| Event log written by a model, read whole | 87.4 | 6.0K |
| Event log replayed into a state | 96.2 | 2.8K |

So finding the statements is not what limits the answer LLM: a filter without a model does as well as the full conversation in context. Over the named sentences, the model calls at write time add two things. One is the order of the effective dates with the retracted statements removed: +7.7 points (interval 3.1 to 13.9), with order-sensitive questions going from 65.4 to 77.9. The other is the replay into a state: +16.5 points over the named sentences. The second backbone (DeepSeek-V4.1-Flash) reads the same named sentences at 71.7%.

**Mention distractors** (worlds 4–6, 302 questions). A program adds about 620 user sentences per world that name the same people, teams and projects and report nothing: small talk, ideas that are explicitly not decisions, notes to self. Events, fact sentences, questions and gold answers stay the same.

| System | Released | With mentions | Difference (95% interval) | Tokens per question |
|---|---|---|---|---|
| RAG, top-12 | 28.8 | 25.5 | −3.3 (−6.2 to −1.0) | 2.7K → 2.8K |
| Sentence index, top-150 | 56.0 | 47.0 | −8.9 (−13.6 to −4.3) | 3.5K → 3.9K |
| Name filter, read whole | 82.8 | 79.1 | −3.6 (−6.6 to −1.0) | 6.4K → 22.5K |
| Fact index, top-100 | 57.9 | 56.0 | −2.0 (−6.0 to 2.0) | 2.4K → 2.4K |
| Mem0, top-100 | 59.9 | 51.0 | −8.9 (−17.7 to 0.3) | 3.1K → 3.0K |
| Event log, read whole | 88.4 | 86.8 | −1.7 (−4.6 to 1.7) | 6.0K → 11.8K |
| Event log replayed into a state | 94.0 | 92.1 | −2.0 (−5.0 to 0.3) | 2.8K → 2.7K |

In the released worlds 99.2% of the sentences that the name filter keeps are fact sentences; with the mentions, 30.6%. Retrieval over short items loses most. What is read whole loses two to four points and pays in length. The replayed state keeps its size.

### 3. When is the state organised?

The draft of 2026-12-01 asked every question after the last session, so it could not tell a state that is kept up to date during the conversation from one that is built when the question arrives. Two experiments were added (Section 4.3; Tables 2 and 10; Figure 5b).

**A state maintained during the conversation** (six worlds). After every session the new log entries are applied to the state. A back-dated report or a retraction restores the last snapshot before its date and replays the entries after it. The extraction and replay prompts are unchanged, and a call applies at most six entries. Final accuracy is 97.1%, against 96.2% for one replay of the final log (difference 0.8, interval −0.5 to 2.8). It takes 259 replay calls per conversation instead of 52.

**Questions inside the conversation** (worlds 4–6, 231 pairs of questions). The same question is asked before and after a session in which the user reports a change late, corrects a report or retracts one. For each such statement, up to three questions are taken whose gold answer changes because of it. The gold answer at a question point follows from what has been said so far: a change that is in effect but not yet reported does not count, and a false report that is not yet retracted does. Each system uses only what it had at that point.

| System | Before | After | Both right |
|---|---|---|---|
| RAG, top-12 | 32.5 | 35.5 | 20.3 |
| Sentence index, top-150 | 65.4 | 58.4 | 49.4 |
| Recursive summary | 66.7 | 55.8 | 47.6 |
| State overwritten in report order | 78.8 | 51.1 | 45.9 |
| Event log, read whole | 95.7 | 96.5 | 94.4 |
| Event-sourced state, replayed on demand | 94.4 | 93.5 | 90.9 |
| Event-sourced state, maintained | 97.8 | 96.5 | 95.7 |
| State table at the question point (check of the questions) | 100.0 | 100.0 | 100.0 |

Memories that follow the order of the reports do not recover after a back-dated statement: the overwritten state loses 28 points and the recursive summary 11. Replay on demand makes no calls at write time and puts 33 replay calls on average (about 172 seconds in our run) before each answer. It uses fewer calls in total than the maintained state when a conversation has fewer than about 8 question points.

### What these experiments do not show

These points are stated in Appendix A and shown in Tables 9 and 10.

- On the question pairs the whole event log does as well as the maintained state. The log is short at these points (3.9K tokens).
- After the statement, the maintained state scores 96.5% and replay on demand 93.5%. Replay on demand ranges from 88.6% to 98.7% over the three worlds.
- The drop of Mem0 with mention distractors has an interval that reaches +0.3.
- The distractor version covers three worlds, one density and seven systems. Its sentences come from 62 templates and are inserted by program.
- The question pairs sit only where a late report, a correction or a retraction changes the answer, so they do not estimate accuracy at an arbitrary point of a conversation. Mem0 and the other library systems were not asked inside the conversation.

### Other changes of that version

- Table 1 (main results) has a row for the name filter. Table 2 (write operations) has rows for the name filter and the maintained state.
- The comparison of the whole log and the replayed state by question type is in the main text (Section 4.3) and in Figure 8a: multi-hop 70.4 → 99.1, aggregate 78.6 → 95.2, history 93.1 → 87.5 (the figure prints whole numbers).
- "Replaying the log into a state at write time" now reads "replaying the log into a state"; when the replay runs is treated separately (point 3).
- Section 3 describes the mention-distractor option and the rule for gold answers inside a conversation. Details are in Appendix B.
- The Conclusion recommends that evaluations of extraction memories include baselines without a model.
- Tables of the 2026-12-01 version → the current version: 1 → Table 3, 2 → Table 1, 3 → Figure 13a, 4 → Table 2, 5 → Table 6, 6 → Figure 7, 7 → Figure 8a, 8 → Figure 9a, 9 → Table 5, 10 → Figure 9b, 11 → Figure 11, 12 → Figure 10, 13 → Figure 12, 14 → Table 7, 15 → Figures 13c and 13d, 16 → Figure 13b.

---

## 中文说明

[`mem-delta.pdf`](mem-delta.pdf) 是当前版本（2027-01-02；27 页，正文在前 8 页）。[`compare_20270102/`](compare_20270102/) 里是 2027-01-02 第一次上传时的四张对比图，那次把图的两套颜色并排放出来供比较。[`human_eval/`](human_eval/) 里是一项还没有做的人工校验：给评审的说明、分成 6 批的 120 道题和答卷模板，不含标准答案。除此之外本仓库只放 PDF；生成器、数据集和运行结果会随论文一起公开。

### 2027-01-02 版本改了什么

这一版只改了颜色和三张表的第一列。没有新增实验，所有数字不变；正文和编号不变。当天上传了两次，最后一条写第二次上传改了什么。

- **表格。** 准确率格子的底色从绿色改成蓝色。加粗的含义不变，仍是参照行以上每一列最好的系统。Table 1 和 Table 4 的第一列改成浅色色块，系统所属的家族名加粗、在本组各行的中间，家族之间只隔一条细线、不留白；原来家族名是斜体，只写在本组第一行。event-sourced memory 的名字加粗。两张表最后一列的表头是 "Second" 下面再写 "All"。Table 3 的三组题型也这样画，组名横过来竖排；原来每组单独占一行。
- **图的颜色。** 事件日志和由它得到的状态改成深红色，原来是青绿色；两者都是线的地方，日志用虚线加空心点。通用提示词的写入式 memory 是青铜金（原来梅紫），Observational Memory 在 Figure 3c 和 Figure 4 里是薄荷色（原来赭色），Figure 12 里每个系统用所属家族的颜色，Figure 9b 的 "correct" 是蓝色。Figure 1 和 Figure 2 跟着改：event-sourced memory 的小图、气泡和得分条是深红色，递归摘要的是青铜金。Figure 8 的矩阵换成和表格一样的蓝色。
- **页面。** Table 3 矮了两行正文的高度，所以第 15 到 20 页的文字上移了一到两行，Table 5 的行距略放宽。正文部分、各图和第 21 到 27 页的位置不变。
- **第二次上传。** 2027-01-02 第一次上传时论文放了两份：`mem-delta.pdf` 是上一版的青绿配色，`mem-delta-warm.pdf` 是深红配色，最后留的是深红这套。和那份深红的文件相比，这次上传只是按上面说的重画了 Table 3、放宽了 Table 5 的行距，别的都一样。`compare_20270102/` 里的图是第一次上传时的。`compare_table1.png`：Table 1 原来的样子、现在的样子，以及另外三种画法（家族之间留白、竖线分栏、最好的一格标玫红）。`compare_hue_main_figures.png`：Figure 3、5、4 的两套颜色。`compare_hue_fig2.png`：Figure 2 下半部分的两套颜色。`page7_teal_vs_warm.png`：两个文件的第 7 页并排。

### 2027-01-01 版本改了什么

这一版重做了表格的样式，并重画了数据图。没有新增实验，所有数字不变。Figure 1 和 Figure 2 没有改。正文只动了图注、交叉引用里的编号，以及附录 D 里的一个词（"ten systems" 改为 "eleven systems"，因为 Figure 8 多了一行）。当天上传了两次，最后一条写第二次上传改了什么。

- **表格。** 表头不再铺底色，也没有竖线；跨列的表头下面有一条短线。每个准确率的格子按数值上底色，区间用小号灰字。加粗的含义改了：现在是"参照行以上每一列最好的系统"，原来是"读入不超过 4K token 的系统里最好的"。所以 Table 1 里加粗的是名单过滤、recall 一列的完整 conversation 和 MemoryOS，以及 composition 一列的 Mem0@300。Table 7 的每一块有了名称；Table 9 的变化量在区间不含零时加粗。Table 3 每组题型单独占一行，表头写全；Table 5 把三个准确率排在一起，"unknown" 的比例单放，各行分成三块。
- **数据图统一外观。** 面板是白底、细边框、浅色网格。柱子用同色系深一档的颜色描边，图例不加框，字体是 Figure 1 和 Figure 2 用的无衬线体。
- **Figure 3。** (a) 里 Mem-Delta 的线改成蓝色，也就是另外两个面板里 RAG 的颜色，这样橙色只表示 Mem0。(c) 占满整张图的高度，不再画"其他系统在同样上下文长度内的最好成绩"那条阶梯线和它与 State 的差距；另外六个 memory 系统画成灰点。
- **Figure 4。** 原来把六个系统画成十个题型上的折线；现在是两行分组柱状图，最后一个面板是全部题目；五个 baseline 用浅色，event-sourced memory 用深色。图例里不再带总准确率。
- **Figure 5。** 柱子的颜色是系统所属的家族，图上方有图例。每一对里浅色的那根是第二种条件，两种条件的名称直接写在最后一对柱子里。柱子上方的变化量在区间不含零时加粗，原来是着色。
- **附录 D。** Figure 7 按家族着色并带图例。Figure 8 合成一张矩阵：题型、敏感标记（原来是折线）和全部题目；系统有 11 个，(a) 新增"覆盖式状态"，(b) 新增 Observational Memory、Mem0@300 和完整 conversation。Figure 9a 分成四块并说明了两种点的含义，9b 用了和 9a 一样的简称。Figure 10 只留"报告顺序"的对照，图例每种条件一行；原来它的 (c)（同一个世界的四种写法）单独成为新的 Figure 12，画成带区间的点，每个系统一个位置。Figure 11 按家族着色，各系统的成本画成点。原来的 Figure 12 现在是 Figure 13，图例每个 backbone 一行，(a) 和 (b) 的柱子上标了数值。
- **编号。** 图的编号，2026-12-28 版 → 当前版：1–9 和 11 不变，10a 和 10b → 10，10c → 12，12 → 13。表的编号不变。全文现在有 10 张表和 13 张图，仍是 27 页。
- **第二次上传。** 和 2027-01-01 第一次上传相比：数据图换成上面说的外观（第一次上传是浅色底、深色边框、深色描边的柱子、带框的图例和 Times 字体）；Figure 4 改成分组柱状图（原来是一行一个题型的点图）；Figure 3a 的蓝线；Figure 10 和 Figure 13 的图例（原来条件名写在柱子里）；Figure 12 改成点（原来是折线）；Figure 11b 改成点（原来是对数轴上的柱子）；Table 3 和 Table 5。正文和编号不变。

### 2026-12-28 版本改了什么

这一版重画了数据图，并把附录 D 的大部分表改成了图。没有新增实验，所有数字不变。Figure 1 和 Figure 2 没有改。附录 D 之外的文字也没有改，只有 Figure 4、Figure 5 的图注和交叉引用里的编号变了。本节里图的编号是 2026-12-28 版的编号，与当前 PDF 的对应见上一节。

- **数据图统一画法。** 面板是浅色底、虚线网格、深色边框。每个系列是一条粗线，有自己的标记形状和 95% 区间带，名称或数值写在线的末端，颜色与线相同。两种条件的对比画成一对柱子，一实一斜纹，变化量写在这对柱子上方。
- **Figure 3 到 Figure 5。** Figure 3 内容不变。Figure 4 原来是热力图，现在把六个系统画成十个题型上的折线；热力图移到附录，是 Figure 8a。Figure 5 仍是三组对比，原来画的是区间，现在画成对的柱子。
- **附录 D。** 11 张表改成了 6 张图。全文现在有 10 张表（原来 21 张）和 12 张图（原来 7 张），仍是 27 页。

  | 图 | 内容 | 取代的表和图（2026-12-25 版的编号） |
  |---|---|---|
  | 7 | 中等档每个世界上的准确率 | Table 5、Figure 7a |
  | 8 | 按题型的准确率（a），按敏感标记的准确率（b） | Table 6、10 |
  | 9 | 成对差值及其区间（a），答错的题错成了什么（b） | Table 7、9 |
  | 10 | 原版世界对"每条报告都按顺序讲"的世界（a、b），同一个世界的四种写法（c） | Table 11、13 |
  | 11 | 估算的 API 成本：写入成本对准确率（a），各系统的成本（b） | Table 12、Figure 7b |
  | 12 | 同一套 RAG 在五个 benchmark 上（a），MEME 分任务（b），LoCoMo 和 LongMemEval-S 分题型（c、d） | Table 16、17、21 |

- **附录 D 保留的表。** 全部系统、回答 prompt 的对照、大规模档、第二个 backbone，以及 Figure 3 和 Figure 5 背后的三张表：证据分布、干扰句、conversation 中途提问。
- **部分面板的细节变少了。** Figure 7 只区分前三个世界和后三个世界，不标出具体是哪一个。Figure 8a 和 Figure 12 只印整数，有些面板的数值要从坐标轴上读。Figure 9a 和 Figure 11b 印出了每一个数值。精确数值会随运行结果一起公开。
- **附录 A。** "Coverage of the tables" 一段改名为 "Coverage of the tables and figures"，并指向新的图。
- **编号。** 表格编号，2026-12-25 版 → 当前版：1–4 不变，8 → 5，14 → 6，15 → 7，18 → 8，19 → 9，20 → 10；其余 11 张就是上表里的图。Figure 1–6 编号不变。

### 2026-12-13 版本改了什么

这一版只改写法和版面。没有新增实验，所有数字不变。当天上传了三次，最后两条分别列出第二次和第三次上传的改动。本节里的图表编号是 2026-12-13 到 2026-12-25 各版的编号；它们在当前 PDF 里的位置见上面两节。

- **摘要和引言。** 两处都按"背景、近期工作、现有 benchmark 的两条 limitation、Mem-Delta 对应的两点设计、结果"的顺序重写。引言把研究问题写成问句，加了一个类比（鞋盒里的收据和记账本），结尾是三条贡献。
- **图。** Figure 1 是新的：三段节选的对话，分别来自 LoCoMo、LongMemEval 和 Mem-Delta。Mem-Delta 那段里，同一个问题在一条迟到的报告前后各问一次，标准答案变了；下面是三个系统的回答。Figure 2 是新的：benchmark 的总览，从模拟器到评分，以及两个时钟和对应的公式。Figure 3 是新的，有三栏：同一套 RAG 在三个 benchmark 上按证据所在 session 数的准确率，各系统在 Mem-Delta 上的同一种划分，以及准确率对上下文大小（2026-12-07 版的 Figure 2）。Figure 4 是新的：按题型的准确率热力图。Figure 5 是新的，画三组成对比较：有无干扰句的世界、同一道题在补报前后、中等档对大规模档。conversation 节选现在是附录 B 的 Figure 6。附录 D 的 Figure 7 是新的：各世界的准确率，以及写入成本对准确率。所有图和表用同一套配色。
- **任务形式化。** 新增 3.1 节，用四条公式写出任务：按生效日期回放得到的状态、提问点已知的陈述、标准答案、被测的 memory。
- **实验。** 第 4 节分四部分：设置、主结果、写入步骤的消融、进一步分析。每段以结论开头。表里有的数字不再在正文里重复。
- **表。** 所有表统一样式，不再带上标记号。附录 A 的 "Coverage of the tables" 一段说明哪些行覆盖的世界较少、哪些格子沿用主 backbone 建的 memory。Table 1 保留 23 行，附录的 Table 4 列出全部 31 行。Table 2 是写入步骤的消融：每行在上一行基础上加一个操作，或者去掉日志；另有顺序敏感题一列。新增 Table 10（按敏感标记分的准确率）。大规模档是附录 D 的 Table 14，正文用 Figure 5c 把它和中等档放在一起比。
- **用词。** 负责作答的模型现在叫 answer LLM，之前的版本叫 reader。@ 后面的数字是检索条数，例如 RAG@12。
- **Limitations。** 正文保留一小段 Limitations 和 Ethics Statement。完整的局限和披露在附录 A "Extended Limitations and Disclosures"。
- **编号。** 表格编号，2026-12-07 版 → 当前版：1 → 1，2 → 16，3 → 2，4 → 3，5–9 不变，10 → 12，11 不变，12 → 13，13 → 14，14 → 15，15 → 17，16–19 → 18–21。Table 4 和 Table 10 是新增的。图：1 → 6，2 → 3c。
- **第二次上传。** 相对 2026-12-13 的第一次上传：Figure 1 和 Figure 2 重画，Figure 1 不再有数据小图；Figure 3、4、7 和 Figure 5 的 c 栏是新的；第 4 节不再列研究问题；表里上标记号说明的内容移到了附录 A；大规模档的表从正文移到附录 D；第 4 节有六句话改短了。表格编号，第一次上传 → 当前版：1–2 不变，3 → 14，4–14 → 3–13，15–21 不变。图：3 → 3c，4 → 5a 和 5b，5 → 6。
- **第三次上传。** 相对第二次上传：Figure 1 和 Figure 2 里的人画成卡通头像，系统画成机器人头；Figure 2 改成一张连贯的图，不再分成带编号的几块，图注也不再按编号叙述；所有图和表换成偏暖的配色。正文、数字和图表编号都没有变。
- **2026-12-14。** Figure 2 里三类 memory 改成白底卡片，左侧一条色条。其余不变。
- **2026-12-22。** 仍然只改图，表里的数字不变。Figure 2 围绕一个例子重画：conversation 画成时间线，事件按生效日期排列，在两个提问点各画一张回放网络，彩色路径是一台设备在持有人之间的流转，蓝色路径的终点就是标准答案。Figure 3 在横轴下方给出题目占比，把 Mem-Delta 上的证据跨度细分成七档并加 95% 区间带，c 栏标出除事件日志和状态之外的系统在给定上下文大小内能达到的最高准确率。Figure 4 在矩阵旁加了总体准确率及其区间。Figure 5 改名为 "Three stress tests"，每个变化带 95% 区间，只有区间不含零时才上色。细分之后 4.2 节有一句话随之修改：无论证据多分散，事件溯源记忆都在 90% 以上（原来分四档时写的是 94%）。
- **2026-12-22，第二次上传。** 只改 Figure 2。中间改成事件超图：实体是圆形图标，事件是放在生效日期上的深色方块，连着它改动的实体，虚线箭头从报告该事件的那句话指向方块。右侧每个提问点一张卡片，画出已知事件回放之后每台设备的持有人，带圈的持有人就是标准答案。图注随之修改。
- **2026-12-24。** 只改 Figure 2，改为白底重画：上排三个带框的面板（conversation、事件日志及其图、两个提问点的回放），下排不加框，是问题、三类 memory 的回答和评分。报告日期对生效日期的散点图移出了主图，它的计数写在中间面板的一行里。图注随之修改，正文和数字不变。
- **2026-12-24，第二次上传。** 改 Figure 1 和 Figure 2。例子里的人物画成圆形头像，名字用普通粗体，只有两台设备保留颜色。Figure 2 增加了小格条：session 的每个 turn 一格（带事实句的 turn 是金色），中间的每个 session 一格，全部事件每两个一格。事件日志的每条记录标出了类型。正文和数字不变。
- **2026-12-24，第三次上传。** 只改 Figure 2。事件日志的每条记录用小图案画出移动的东西，并用一条横条表示报告的延迟；第一条记录现在标出它是对一条早先错误报告的更正。图里的两台设备和项目画成图案，每台设备下面用小格条列出它的全部事件，一条高亮带标出第二个提问点从问题到答案的路径。全部事件按附录的五类计数（180 条按时、19 条迟报、18 条提前、5 条更正、4 条待生效），另有 16 条被撤回的报告；之前的图把它们并成了三组。下排增加了两个提问点的标准答案、已读 session 的小格条（每个 session 一格）、检索为这道题取回的 round（四句事实里只有两句）、各系统解释的片段，以及三个系统在全部 612 题上的准确率和它们对这道题的回答。图注随之修改，正文和数字不变。
- **2026-12-24，第四次上传。** 改 Figure 1 和 Figure 2。三类 memory 不再用小机器人头表示，改成小图案：检索是放大镜下的一页纸，被改写的文本是便签加铅笔，事件日志是一页账本。对号和叉号改成印刷体符号，紧跟在各自的回答后面。正文和数字不变。
- **2026-12-24，第五次上传。** 只改 Figure 2：减少小字注释。同一件事只说一次：session 之间的小格条只在第一条上标注；事件日志的记录只有在告知日期和生效日期不同的时候才写告知日期；日期只写在记录上，下排的回放列表里不再重复。另外去掉了一条图例、公式上方的一行说明和几处重复的日期。正文和数字不变。
- **2026-12-25。** 只改 Figure 2：再简化三处小字。评分框的脚注和回答一列的列标题去掉了。按类型列出的事件计数压成一句（226 个事件，其中 46 个早于或晚于生效日期告知），下面的小格条改为每个事件一格、按生效日期排序；按类型的计数见附录。正文和数字不变。

### 2026-12-07 版本补充了什么

那一版针对 2026-12-01 稿收到的三点意见：

1. 引言对已有 benchmark 的概括不准确；
2. 系统可能凭词汇就把事实句挑出来；
3. 实验没有把"何时整理状态"和"对存下的陈述做什么操作"分开。

新增一项对已有结果的分析和四个实验，都沿用主实验的 backbone 和评分方式。数字是准确率（%）。区间是 95% 区间，来自 bootstrap（先对世界重采样，再对题目重采样）。下面的章节、表格和图的编号都指当前 PDF。

#### 1. 对已有 benchmark 的概括：已更正，并换成实测

2026-12-01 稿写"已有 benchmark 先写对话再出题，答案在一两个 turn 里"。这对 LongMemEval 不成立：它先出题，把答案拆成 evidence statement，再围绕每条 statement 生成一个 session（原文 3.2 节）；它有 64.8% 的题，证据分布在 2 个以上 session。摘要、引言和第 3 节已不再有这个说法，相关工作一节现在写的是 LongMemEval 的实际构造方式。

现在的动机来自一项实测（引言、Figure 3a、Table 8）：同一套 RAG（约 3K token 上下文）的准确率，按"证据分布在几个 session"分组。

| 证据所在的 session 数 | 1 | 2 | 3 | 4 个以上 | 需要 3 个以上的题占比 |
|---|---|---|---|---|---|
| LoCoMo | 90.6 | 75.8 | 73.1 | 59.3 | 8.2% |
| LongMemEval-S | 90.3 | 77.6 | 43.9 | 21.2 | 14.8% |
| Mem-Delta | 93.5 | 27.4 | 23.1 | 7.8 | 67.2% |

Mem-Delta 每题证据所在 session 数的中位数是 4。分散程度也不是全部差别：同样是证据在 2 个 session 的题，检索到的片段包含全部证据的比例在 LongMemEval-S 上是 86.8%，在 Mem-Delta 上是 9.7%，因为其中一条陈述往往不提被问的实体。

#### 2. 事实句能不能凭词汇找出来？

在已发布的世界里可以：除事实句外，没有别的句子提到世界里的实体。两个实验量化了由此带来的后果（4.2 和 4.4 节；Table 1、2、9；Figure 5a）。

**名单过滤后整份阅读**（6 个世界，612 题；写入时不用模型）。保留所有含名字、楼层、金额或日期的 user 句子，按说话顺序全部交给 answer LLM。

| | 准确率 | 每题 token |
|---|---|---|
| 句子级检索，top-150 | 52.1 | 3.5K |
| 名单过滤，名单只从 conversation 里识别 | 77.6 | 7.8K |
| 名单过滤，名单取自世界的词表 | 79.7 | 6.4K |
| Mem0，top-300 | 77.8 | 9.9K |
| 全文进上下文 | 78.6 | 495K |
| 模型写的事件日志，整份阅读 | 87.4 | 6.0K |
| 事件日志回放成状态 | 96.2 | 2.8K |

所以"找到陈述"不是 answer LLM 的瓶颈：不用模型的过滤就和全文进上下文一样高。在这些带名字的句子之上，写入时的模型调用多出两样东西。一是按生效日期排序并去掉被撤回的陈述：+7.7 分（区间 3.1 到 13.9），其中顺序敏感题从 65.4 升到 77.9。二是回放成状态：比带名字的句子高 16.5 分。第二个 backbone（DeepSeek-V4.1-Flash）读同样的句子是 71.7%。

**干扰句版本**（世界 4–6，302 题）。用程序在每个世界加入约 620 句 user 的话，它们提到同一批人、团队和项目，但不报告任何变化：闲聊、明确说还没决定的想法、给自己的提醒。事件、事实句、题目和标准答案都不变。

| 系统 | 原版 | 加干扰句 | 差值（95% 区间） | 每题 token |
|---|---|---|---|---|
| RAG，top-12 | 28.8 | 25.5 | −3.3（−6.2 到 −1.0） | 2.7K → 2.8K |
| 句子级检索，top-150 | 56.0 | 47.0 | −8.9（−13.6 到 −4.3） | 3.5K → 3.9K |
| 名单过滤，整份阅读 | 82.8 | 79.1 | −3.6（−6.6 到 −1.0） | 6.4K → 22.5K |
| 事实索引，top-100 | 57.9 | 56.0 | −2.0（−6.0 到 2.0） | 2.4K → 2.4K |
| Mem0，top-100 | 59.9 | 51.0 | −8.9（−17.7 到 0.3） | 3.1K → 3.0K |
| 事件日志，整份阅读 | 88.4 | 86.8 | −1.7（−4.6 到 1.7） | 6.0K → 11.8K |
| 事件日志回放成状态 | 94.0 | 92.1 | −2.0（−5.0 到 0.3） | 2.8K → 2.7K |

在已发布的世界里，名单过滤留下的句子有 99.2% 是事实句；加入干扰句后是 30.6%。按短条目检索的系统掉得最多。整份阅读的掉 2 到 4 分，代价是上下文变长。回放出的状态大小不变。

#### 3. 状态在什么时候整理？

2026-12-01 稿所有题都在最后一个 session 之后问，所以分不出"在 conversation 过程中就维护好的状态"和"提问时才建的状态"。新增两个实验（4.3 节；Table 2、10；Figure 5b）。

**在 conversation 过程中维护状态**（6 个世界）。每个 session 之后把新的日志条目应用到状态上。遇到补报或撤回，就恢复其日期之前最近的快照，重放之后的条目。抽取和回放的 prompt 不变，每次调用最多应用 6 条。最终准确率 97.1%，对最终日志一次性回放是 96.2%（差 0.8，区间 −0.5 到 2.8）。每个 conversation 需要 259 次回放调用，一次性回放是 52 次。

**在 conversation 中途提问**（世界 4–6，231 对题）。同一道题在某个 session 的前后各问一次，在这个 session 里 user 补报了一个变化、更正了一条报告或撤回了一条报告。每条这样的陈述最多取 3 道"标准答案因它而变"的题。提问点的标准答案只由截至当时说过的话决定：已生效但还没报告的变化不算，还没撤回的错误报告算。每个系统只能用它当时已有的东西。

| 系统 | 之前 | 之后 | 两次都对 |
|---|---|---|---|
| RAG，top-12 | 32.5 | 35.5 | 20.3 |
| 句子级检索，top-150 | 65.4 | 58.4 | 49.4 |
| 递归摘要 | 66.7 | 55.8 | 47.6 |
| 按讲述顺序覆盖的状态 | 78.8 | 51.1 | 45.9 |
| 事件日志，整份阅读 | 95.7 | 96.5 | 94.4 |
| 事件溯源的状态，提问时才回放 | 94.4 | 93.5 | 90.9 |
| 事件溯源的状态，在线维护 | 97.8 | 96.5 | 95.7 |
| 提问点的状态表（用来检查题目） | 100.0 | 100.0 | 100.0 |

按讲述顺序维护的 memory 在补报之后恢复不过来：覆盖式状态掉 28 分，递归摘要掉 11 分。提问时才回放在写入时不需要调用，但每次作答前平均要 33 次回放调用（在我们的运行中约 172 秒）。一个 conversation 的提问点少于约 8 个时，它的总调用比在线维护少。

#### 这些实验没有说明的事

这些写在论文的附录 A 里，对应的数字在 Table 9 和 Table 10。

- 在这些成对的题上，整份事件日志和在线维护的状态一样好。此时日志很短（3.9K token）。
- 陈述之后的那次提问，在线维护是 96.5%，提问时回放是 93.5%。提问时回放在三个世界上是 88.6% 到 98.7%。
- Mem0 在干扰句版本上的下降，区间上端到 +0.3。
- 干扰句版本只有 3 个世界、一种密度、7 个系统。句子来自 62 个模板，由程序插入。
- 成对的题只出在补报、更正或撤回改变了答案的地方，不能代表 conversation 中任意时刻的准确率。Mem0 等通过自带库运行的系统没有在中途提问。

#### 那一版的其他改动

- Table 1（主结果）有名单过滤一行。Table 2（写入时的操作）有名单过滤和在线维护两行。
- "整份日志"和"回放成状态"按题型的对比在正文 4.3 节和 Figure 8a：多跳题 70.4 → 99.1，聚合题 78.6 → 95.2，历史题 93.1 → 87.5（图里印的是整数）。
- "replaying the log into a state at write time" 改为 "replaying the log into a state"；回放在何时进行另作讨论（见第 3 点）。
- 第 3 节说明了干扰句选项，以及 conversation 中途提问时标准答案的规则。细节在附录 B。
- 结论建议：评估抽取类 memory 时应带上不用模型的 baseline。
- 2026-12-01 版的表 → 当前版：1 → Table 3，2 → Table 1，3 → Figure 13a，4 → Table 2，5 → Table 6，6 → Figure 7，7 → Figure 8a，8 → Figure 9a，9 → Table 5，10 → Figure 9b，11 → Figure 11，12 → Figure 10，13 → Figure 12，14 → Table 7，15 → Figure 13c 和 13d，16 → Figure 13b。
