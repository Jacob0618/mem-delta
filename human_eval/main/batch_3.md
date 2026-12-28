# Batch 3 (main)

20 items, 539 statements. Fill `answers_batch_3.csv` (one row per item).

**Task.** Each item gives statements that a user made to an assistant over several months, with the date of each conversation, and a question asked on the date shown. Answer the question from the statements alone. Write "unknown" if they do not determine the answer.

每道题给出一位用户在几个月里对助手说过的话（每条前面是那次 conversation 的日期），以及在所示日期提出的一个问题。只根据这些陈述回答问题；如果陈述不足以确定答案，写 unknown。

Read [`guide.md`](guide.md) before you start: it says how the statements are to be read and gives a worked example.

---

## H013

**Question date:** 2025-08-09

**Statements** (12; the date in brackets is the day of the conversation in which the user said it):

1. [2025-01-19] Project Harrier belongs to Harbor, with Farid as DRI and a budget of 160K.
2. [2025-01-19] Plover is a project owned by Dynamo. Nikhil is its DRI, and its budget is 100K.
3. [2025-03-27] Wren's budget was adjusted to exactly match Harrier's current budget.
4. [2025-03-27] The spare ThinkPad is now with Jamal.
5. [2025-03-27] Keiko is transferring to Onyx, effective today.
6. [2025-05-03] The project formerly known as Wren now goes by Lark.
7. [2025-05-03] Mei has picked up the survey drone.
8. [2025-05-03] Scheduled change, effective 2025-05-09 and not before then: "Dana just switched teams and is now on the team that Raven's DRI is on."
9. [2025-07-12] Lark received an extra 30K in budget.
10. [2025-07-12] There was talk of Jonas joining Onyx, but it fell through and Jonas is staying put.
11. [2025-07-12] As of today, Felix is part of Priya's team.
12. [2025-07-12] Please record this ahead of time. It becomes true on 2025-08-16 and not a day earlier: "From here on, Dunlin is owned by the team that Curlew's DRI is on."

**Question:** How much budget (in K) does Lark have right now?

**Answer format:** an integer

---

## H058

**Question date:** 2025-08-27

**Statements** (11; the date in brackets is the day of the conversation in which the user said it):

1. [2025-01-12] Kwame is allergic to sesame.
2. [2025-01-12] Dunlin is a project owned by Kepler. Viktor is its DRI, and its budget is 110K.
3. [2025-01-12] Lucas's birthday is in November.
4. [2025-01-26] Heron has been handed over to Quartz.
5. [2025-01-26] Sofia is the new DRI for Tern.
6. [2025-01-26] 20K of Dunlin's budget went to a user study.
7. [2025-03-06] Egret spent 20K of its budget on a design agency.
8. [2025-03-06] Condor has been rebranded. The project is now called Lark.
9. [2025-03-20] Ingrid was thinking about moving to Nimbus, but decided against it, so nothing changes there.
10. [2025-03-20] This one slipped through. It already took effect back on 2025-02-15: "Egret's budget was adjusted to exactly match Dunlin's current budget."
11. [2025-03-20] Scheduled change, effective 2025-03-26 and not before then: "The team that Dunlin's DRI is on packed up and moved to floor 12."

**Question:** What is Egret's current budget, in K?

**Answer format:** an integer

---

## H105

**Question date:** 2025-09-11

**Statements** (28; the date in brackets is the day of the conversation in which the user said it):

1. [2025-01-07] Quartz is one of our teams: Dmitri and Hiro. The team is based on floor 12.
2. [2025-01-07] Dynamo is one of our teams: Felix, Aiko and Priya. The team is based on floor 6.
3. [2025-01-13] Team Pinnacle consists of Ingrid, Omar, Leila and Jamal. They sit on floor 7.
4. [2025-01-13] Mosaic is one of our teams: Sofia, Lars and Kwame. The team is based on floor 2.
5. [2025-01-13] Mateo currently has the Kindle.
6. [2025-02-03] From here on, Wren is owned by Aiko's team.
7. [2025-03-05] As of today, Jonas is part of Atlas.
8. [2025-03-05] Leila and Priya traded places, so each of them is now on the other's old team.
9. [2025-03-05] Ownership of Lark now sits with Quartz.
10. [2025-03-05] Scheduled change, effective 2025-03-11 and not before then: "Aiko's team is now based on floor 2."
11. [2025-03-16] The team formerly known as Dynamo now goes by Lumen.
12. [2025-03-16] Please record this ahead of time. It becomes true on 2025-06-17 and not a day earlier: "Jamal and Mei have swapped teams."
13. [2025-06-14] A new team called Kepler has been formed. It sits on floor 11.
14. [2025-06-14] Odette just switched teams and is now on Kepler.
15. [2025-06-14] I found a note I never passed on. It is dated 2025-02-21 and it took effect that day: "Dunlin gave up 25K of its budget, which went to Wren."
16. [2025-06-14] I found a note I never passed on. It is dated 2025-05-30 and it took effect that day: "Leila is returning to their previous team."
17. [2025-06-22] Fjord asked about relocating to floor 11, but the request was denied, so no move.
18. [2025-06-22] The DRI of Harrier has picked up the test Pixel.
19. [2025-06-22] The team that owns Wren packed up and moved onto the floor where Kepler sits.
20. [2025-07-21] Leila has gone back to the team they were on before.
21. [2025-08-04] Bruno is transferring to Mateo's team, effective today.
22. [2025-08-04] Omar is allergic to pollen.
23. [2025-08-04] I got something wrong on 2025-07-30, when I said: "The label printer is now with Dana." Please replace it with what really happened that day: "The label printer is now with Leila."
24. [2025-08-04] Please record this ahead of time. It becomes true on 2025-08-12 and not a day earlier: "Wren spent 10K of its budget on an offsite workshop."
25. [2025-08-04] Fjord has been dissolved and folded into Harbor. All of Fjord's people and projects now belong to Harbor.
26. [2025-08-04] Advance notice. This is already decided but only takes effect on 2025-08-14, not before: "Sofia and Anika traded places, so each of them is now on the other's old team."
27. [2025-08-04] I got something wrong on 2025-07-25, when I said: "Kwame is the new DRI for Kestrel." Please replace it with what really happened that day: "Jamal has taken over as DRI of Kestrel."
28. [2025-08-04] Remember the change that was scheduled for 2025-08-12, namely "Wren spent 10K of its budget on an offsite workshop." It is off. Nothing changes on that day.

**Question:** On which floor does the person who currently has the label printer sit (i.e. the floor of that person's team)?

**Answer format:** an integer (the floor number)

---

## H110

**Question date:** 2025-08-09

**Statements** (74; the date in brackets is the day of the conversation in which the user said it):

1. [2025-01-12] Team Onyx consists of Sofia, Rosa, Farid and Priya. They sit on floor 6.
2. [2025-01-12] Jacana is a project owned by Indigo. Jamal is its DRI, and its budget is 100K.
3. [2025-01-12] Jonas currently has the Quest headset.
4. [2025-01-14] Project Wren belongs to Lumen, with Pavel as DRI and a budget of 200K.
5. [2025-01-14] The test Pixel is with Farid at the moment.
6. [2025-01-14] Project Dunlin belongs to Nimbus, with Keiko as DRI and a budget of 160K.
7. [2025-01-16] Tern is a project owned by Nimbus. Keiko is its DRI, and its budget is 110K.
8. [2025-01-16] Raven is a project owned by Harbor. Hiro is its DRI, and its budget is 80K.
9. [2025-01-16] Odette is allergic to shellfish.
10. [2025-01-23] Farid currently has the oscilloscope.
11. [2025-01-23] Jamal currently has the Canon camera.
12. [2025-01-23] The demo iPad is with Jamal at the moment.
13. [2025-02-08] Hugo has a pet named Nacho.
14. [2025-02-08] The Steam Deck got passed along to Bruno.
15. [2025-02-08] Fjord is back on the floor it was on before.
16. [2025-02-08] I need to take something back. On 2025-02-07 I said: "Bruno is transferring to Harbor, effective today." That was wrong and nothing of the sort happened.
17. [2025-03-01] The Quest headset and the Canon camera changed hands: the two people holding them swapped devices with each other.
18. [2025-03-06] Dynamo and Onyx have swapped floors.
19. [2025-03-06] I got something wrong on 2025-02-22, when I said: "As of today, Ingrid is part of Lumen." Please replace it with what really happened that day: "Jamal just switched teams and is now on Lumen."
20. [2025-03-06] Correction: on 2025-02-26 I told you this: "The oscilloscope is now with Jonas." I mixed things up. What actually happened that day is this: "The oscilloscope got passed along to Bruno."
21. [2025-03-11] Jamal has moved over to the team that owns Plover.
22. [2025-03-11] I found a note I never passed on. It is dated 2025-03-03 and it took effect that day: "Anika and Bruno traded places, so each of them is now on the other's old team."
23. [2025-03-11] Scheduled change, effective 2025-03-17 and not before then: "Hiro just switched teams and is now on Harbor."
24. [2025-03-21] Whoever has the Canon camera has taken over as DRI of Jacana.
25. [2025-03-21] Whoever is holding the Canon camera right now has picked up the demo iPad.
26. [2025-03-21] I need to take something back. On 2025-03-13 I said: "As of today, Ingrid is part of Ember." That was wrong and nothing of the sort happened.
27. [2025-03-21] Remember the change that was scheduled for 2025-03-26, namely "Lucas has moved over to Onyx." It is off. Nothing changes on that day.
28. [2025-03-26] Rosa has moved over to Pinnacle.
29. [2025-03-26] Farid has moved over to Pinnacle.
30. [2025-03-26] Lucas has moved over to Pinnacle.
31. [2025-03-28] Whoever is holding the test Pixel right now has gone back to the team they were on before.
32. [2025-03-28] Egret has been rebranded. The project is now called Heron.
33. [2025-03-28] The Canon camera has gone back to whoever had it before.
34. [2025-04-13] Hugo and Farid have swapped teams.
35. [2025-04-13] The team that owns Harrier packed up and moved to floor 11.
36. [2025-04-13] Aiko has moved over to Dynamo.
37. [2025-04-16] Mei's team and Ember have swapped floors.
38. [2025-04-16] I found a note I never passed on. It is dated 2025-03-07 and it took effect that day: "Anika has picked up the Canon camera."
39. [2025-04-17] Lucas offered to take over as DRI of Curlew, but leadership said no, so the DRI stays the same.
40. [2025-04-17] The demo iPad was returned to its previous holder.
41. [2025-04-17] Farid asked to borrow the Canon camera, but it was not available, so it did not change hands.
42. [2025-05-03] The project formerly known as Wren now goes by Lark.
43. [2025-05-03] Mei has picked up the survey drone.
44. [2025-05-03] Scheduled change, effective 2025-05-09 and not before then: "Dana just switched teams and is now on the team that Raven's DRI is on."
45. [2025-05-25] Harrier's budget was adjusted to exactly match Plover's current budget.
46. [2025-05-25] The person holding the Steam Deck and Hugo have swapped teams.
47. [2025-05-25] Outside of work, Sofia is really into chess boxing.
48. [2025-05-25] I need to take something back. On 2025-05-20 I said: "Rosa and Quinn have swapped teams." That was wrong and nothing of the sort happened.
49. [2025-06-06] The DRI role on Tern has gone back to the previous DRI.
50. [2025-06-06] This one slipped through. It already took effect back on 2025-06-01: "Odette has picked up the Quest headset."
51. [2025-06-06] Advance notice. This is already decided but only takes effect on 2025-06-12, not before: "Keiko has gone back to the team they were on before."
52. [2025-06-11] Whoever has the Canon camera has moved over to Garnet.
53. [2025-06-11] Correction: on 2025-06-05 I told you this: "From here on, Shrike is owned by Pinnacle." I mixed things up. What actually happened that day is this: "Ownership of Shrike now sits with Lumen."
54. [2025-06-11] Correction: on 2025-06-09 I told you this: "Lucas and Aiko traded places, so each of them is now on the other's old team." I misspoke. That never happened, so please disregard it.
55. [2025-06-27] Hugo has taken over as DRI of Lark.
56. [2025-06-27] Whoever has the test Pixel has moved over to Dana's team.
57. [2025-06-27] Please record this ahead of time. It becomes true on 2025-08-19 and not a day earlier: "As of today, Jacana's DRI is part of Hiro's team."
58. [2025-07-07] As of today, whoever has the demo iPad is part of Garnet.
59. [2025-07-07] Nikhil has a pet named Olive.
60. [2025-07-07] The spare ThinkPad is now with Lucas.
61. [2025-07-15] Jamal has picked up the survey drone.
62. [2025-07-15] Belated update that I should have given you on 2025-06-23, which is when it happened: "The spare ThinkPad was returned to its previous holder."
63. [2025-07-19] As of today, Jacana's DRI is part of Aiko's team.
64. [2025-07-19] The DRI of Lark has taken over as DRI of Tern.
65. [2025-07-19] Plover has been handed back to the team that owned it before.
66. [2025-07-19] I got something wrong on 2025-07-09, when I said: "Rosa is transferring to Cirrus, effective today." Please replace it with what really happened that day: "Odette is transferring to Cirrus, effective today."
67. [2025-07-24] Lucas and Dana have swapped teams.
68. [2025-07-24] There was talk of Aiko joining Juniper, but it fell through and Aiko is staying put.
69. [2025-07-24] As of today, Tern's DRI is part of Harbor.
70. [2025-07-24] Belated update that I should have given you on 2025-06-17, which is when it happened: "Plover has been handed over to Keiko's team."
71. [2025-08-04] The oscilloscope has gone back to whoever had it before.
72. [2025-08-04] From now on, the DRI on Harrier is Rosa.
73. [2025-08-04] I found a note I never passed on. It is dated 2025-06-03 and it took effect that day: "Shrike spent 30K of its budget on a design agency."
74. [2025-08-04] Belated update that I should have given you on 2025-07-28, which is when it happened: "Felix is transferring to the team that owns Shrike, effective today."

**Question:** Which shared devices are currently held by members of Onyx? List all of them.

**Answer format:** a list of device names (complete, no extras)

---

## H117

**Question date:** 2025-07-15

**Statements** (9; the date in brackets is the day of the conversation in which the user said it):

1. [2025-01-11] Lumen is one of our teams: Yara, Anika, Nikhil and Kwame. The team is based on floor 6.
2. [2025-01-11] Outside of work, Mei is really into salsa dancing.
3. [2025-01-11] Team Borealis consists of Lars, Farid and Jonas. They sit on floor 10.
4. [2025-03-24] Lumen has been dissolved and folded into Garnet. All of Lumen's people and projects now belong to Garnet.
5. [2025-03-24] Avocet's DRI has picked up the survey drone.
6. [2025-04-07] Garnet has been renamed. The team is now called Harbor.
7. [2025-04-07] The survey drone is now with whoever is holding the Quest headset right now.
8. [2025-04-07] The test Pixel got passed along to Quinn.
9. [2025-04-07] Please record this ahead of time. It becomes true on 2025-07-04 and not a day earlier: "From here on, Raven is owned by Ridgeline."

**Question:** Which team is Kwame on right now?

**Answer format:** one team name

---

## H119

**Question date:** 2025-08-09

**Statements** (22; the date in brackets is the day of the conversation in which the user said it):

1. [2025-01-23] Farid currently has the oscilloscope.
2. [2025-01-23] Jamal currently has the Canon camera.
3. [2025-01-23] The demo iPad is with Jamal at the moment.
4. [2025-03-21] Whoever has the Canon camera has taken over as DRI of Jacana.
5. [2025-03-21] Whoever is holding the Canon camera right now has picked up the demo iPad.
6. [2025-03-21] I need to take something back. On 2025-03-13 I said: "As of today, Ingrid is part of Ember." That was wrong and nothing of the sort happened.
7. [2025-03-21] Remember the change that was scheduled for 2025-03-26, namely "Lucas has moved over to Onyx." It is off. Nothing changes on that day.
8. [2025-04-16] Mei's team and Ember have swapped floors.
9. [2025-04-16] I found a note I never passed on. It is dated 2025-03-07 and it took effect that day: "Anika has picked up the Canon camera."
10. [2025-04-17] Lucas offered to take over as DRI of Curlew, but leadership said no, so the DRI stays the same.
11. [2025-04-17] The demo iPad was returned to its previous holder.
12. [2025-04-17] Farid asked to borrow the Canon camera, but it was not available, so it did not change hands.
13. [2025-04-24] As of today, whoever has the Quest headset is part of Anika's team.
14. [2025-04-24] Bruno is originally from Winnipeg.
15. [2025-04-24] Garnet has relocated to floor 4.
16. [2025-05-12] Ownership of Harrier now sits with Garnet.
17. [2025-05-12] From here on, Heron is owned by Pinnacle.
18. [2025-05-12] I found a note I never passed on. It is dated 2025-04-06 and it took effect that day: "From now on, the DRI on Curlew is Pavel."
19. [2025-05-12] Correction: on 2025-04-24 I told you this: "As of today, whoever has the Quest headset is part of Anika's team." I misspoke. That never happened, so please disregard it.
20. [2025-07-07] As of today, whoever has the demo iPad is part of Garnet.
21. [2025-07-07] Nikhil has a pet named Olive.
22. [2025-07-07] The spare ThinkPad is now with Lucas.

**Question:** Which floor is Jamal's team based on right now?

**Answer format:** an integer (the floor number)

---

## H107

**Question date:** 2025-09-11

**Statements** (6; the date in brackets is the day of the conversation in which the user said it):

1. [2025-01-16] Plover is a project owned by Juniper. Dmitri is its DRI, and its budget is 150K.
2. [2025-01-16] The Canon camera is with Sofia at the moment.
3. [2025-01-16] Outside of work, Bruno is really into birdwatching.
4. [2025-03-14] Quartz has been dissolved and folded into Pinnacle. All of Quartz's people and projects now belong to Pinnacle.
5. [2025-03-14] This one slipped through. It already took effect back on 2025-03-03: "Juniper packed up and moved to floor 7."
6. [2025-03-14] Correction: on 2025-02-27 I told you this: "From here on, Dunlin is owned by Atlas." I misspoke. That never happened, so please disregard it.

**Question:** Which floor is the team that currently owns Plover based on?

**Answer format:** an integer (the floor number)

---

## H065

**Question date:** 2025-07-15

**Statements** (3; the date in brackets is the day of the conversation in which the user said it):

1. [2025-05-27] The team that owns Tern has moved back to its previous floor.
2. [2025-05-27] Outside of work, Hiro is really into curling.
3. [2025-05-27] Belated update that I should have given you on 2025-05-18, which is when it happened: "Farid is transferring to the team that owns Dunlin, effective today."

**Question:** What is Hiro really into outside of work?

**Answer format:** a short string

---

## H016

**Question date:** 2025-08-11

**Statements** (3; the date in brackets is the day of the conversation in which the user said it):

1. [2025-01-20] Noor has a pet named Peanut.
2. [2025-01-20] Jacana is a project owned by Borealis. Carmen is its DRI, and its budget is 80K.
3. [2025-01-20] Outside of work, Isla is really into curling.

**Question:** What is the name of Noor's pet?

**Answer format:** a short string

---

## H059

**Question date:** 2025-07-15

**Statements** (19; the date in brackets is the day of the conversation in which the user said it):

1. [2025-01-08] Team Garnet consists of Hiro, Carmen and Greta. They sit on floor 7.
2. [2025-01-08] Ridgeline is one of our teams: Hugo and Quinn. The team is based on floor 2.
3. [2025-01-08] Team Dynamo consists of Priya, Leila and Esme. They sit on floor 8.
4. [2025-01-13] Esme has a pet named Waffles.
5. [2025-01-13] Quartz is one of our teams: Tariq, Omar and Felix. The team is based on floor 5.
6. [2025-02-07] Ridgeline has relocated to the same floor as Dynamo.
7. [2025-02-07] This one slipped through. It already took effect back on 2025-01-30: "Raven gave up 20K of its budget, which went to Dunlin."
8. [2025-03-28] The Steam Deck was returned to its previous holder.
9. [2025-03-28] Lucas just switched teams and is now on Borealis.
10. [2025-03-28] This one slipped through. It already took effect back on 2025-03-07: "Jacana and Kestrel have swapped owning teams."
11. [2025-03-28] This one slipped through. It already took effect back on 2025-03-17: "Tariq has moved over to Atlas."
12. [2025-03-28] The team formerly known as Dynamo now goes by Kepler.
13. [2025-03-28] I found a note I never passed on. It is dated 2025-03-21 and it took effect that day: "Pavel's team packed up and moved to floor 5."
14. [2025-04-09] Tariq has gone back to the team they were on before.
15. [2025-04-09] Hugo has picked up the Steam Deck.
16. [2025-06-03] Sofia is returning to their previous team.
17. [2025-06-03] Harrier's budget has been reset to 190K.
18. [2025-06-03] As of today, Hiro is part of Indigo.
19. [2025-06-03] Belated update that I should have given you on 2025-04-22, which is when it happened: "Quartz and Ridgeline have swapped floors."

**Question:** Which floor is Tariq's team based on right now?

**Answer format:** an integer (the floor number)

---

## H056

**Question date:** 2025-07-15

**Statements** (119; the date in brackets is the day of the conversation in which the user said it):

1. [2025-01-08] Team Garnet consists of Hiro, Carmen and Greta. They sit on floor 7.
2. [2025-01-08] Ridgeline is one of our teams: Hugo and Quinn. The team is based on floor 2.
3. [2025-01-08] Team Dynamo consists of Priya, Leila and Esme. They sit on floor 8.
4. [2025-01-10] Sofia's birthday is in September.
5. [2025-01-10] Team Indigo consists of Odette, Lucas, Mei and Dana. They sit on floor 11.
6. [2025-01-11] Lumen is one of our teams: Yara, Anika, Nikhil and Kwame. The team is based on floor 6.
7. [2025-01-11] Outside of work, Mei is really into salsa dancing.
8. [2025-01-11] Team Borealis consists of Lars, Farid and Jonas. They sit on floor 10.
9. [2025-01-13] Esme has a pet named Waffles.
10. [2025-01-13] Quartz is one of our teams: Tariq, Omar and Felix. The team is based on floor 5.
11. [2025-01-15] Felix is originally from Valparaiso.
12. [2025-01-15] Ember is one of our teams: Sofia and Pavel. The team is based on floor 3.
13. [2025-01-15] The Kindle is with Carmen at the moment.
14. [2025-01-23] Outside of work, Farid is really into astrophotography.
15. [2025-01-23] Project Osprey belongs to Ember, with Yara as DRI and a budget of 120K.
16. [2025-01-23] Lars is originally from Halifax.
17. [2025-01-25] The Canon camera is with Dana at the moment.
18. [2025-01-25] The Quest headset is with Hugo at the moment.
19. [2025-01-25] Hugo currently has the demo iPad.
20. [2025-02-10] From here on, Dunlin is owned by Indigo.
21. [2025-02-12] Ownership of Dunlin now sits with Quartz.
22. [2025-02-12] 25K was moved from Tern's budget to Dunlin's.
23. [2025-02-26] Jonas has moved over to Atlas.
24. [2025-02-26] Felix just switched teams and is now on Atlas.
25. [2025-02-26] The Canon camera and the spare ThinkPad changed hands: the two people holding them swapped devices with each other.
26. [2025-03-03] Omar and Odette traded places, so each of them is now on the other's old team.
27. [2025-03-03] Garnet asked about relocating to floor 10, but the request was denied, so no move.
28. [2025-03-03] From here on, Lark is owned by Borealis.
29. [2025-03-03] Correction: on 2025-02-22 I told you this: "Omar has moved over to Dynamo." I mixed things up. What actually happened that day is this: "Quinn just switched teams and is now on Dynamo."
30. [2025-03-05] As of today, Leila is part of Felix's team.
31. [2025-03-05] The DRI of Jacana is the new DRI for Egret.
32. [2025-03-05] The Steam Deck and the Canon camera changed hands: the two people holding them swapped devices with each other.
33. [2025-03-09] Esme has moved over to Borealis.
34. [2025-03-09] A move to floor 3 was floated for Ember, but it is not happening.
35. [2025-03-24] Lumen has been dissolved and folded into Garnet. All of Lumen's people and projects now belong to Garnet.
36. [2025-03-24] Avocet's DRI has picked up the survey drone.
37. [2025-03-28] The Steam Deck was returned to its previous holder.
38. [2025-03-28] Lucas just switched teams and is now on Borealis.
39. [2025-03-28] This one slipped through. It already took effect back on 2025-03-07: "Jacana and Kestrel have swapped owning teams."
40. [2025-03-28] This one slipped through. It already took effect back on 2025-03-17: "Tariq has moved over to Atlas."
41. [2025-03-28] The team formerly known as Dynamo now goes by Kepler.
42. [2025-03-28] I found a note I never passed on. It is dated 2025-03-21 and it took effect that day: "Pavel's team packed up and moved to floor 5."
43. [2025-04-01] Greta has taken over as DRI of Avocet.
44. [2025-04-01] Mei is transferring to Kepler, effective today.
45. [2025-04-01] A new team called Onyx has been formed. It sits on floor 7.
46. [2025-04-07] Garnet has been renamed. The team is now called Harbor.
47. [2025-04-07] The survey drone is now with whoever is holding the Quest headset right now.
48. [2025-04-07] The test Pixel got passed along to Quinn.
49. [2025-04-07] Please record this ahead of time. It becomes true on 2025-07-04 and not a day earlier: "From here on, Raven is owned by Ridgeline."
50. [2025-04-09] Tariq has gone back to the team they were on before.
51. [2025-04-09] Hugo has picked up the Steam Deck.
52. [2025-04-10] Ember no longer exists as a team: it was merged into Harbor, and everyone and every project from Ember is now part of Harbor.
53. [2025-04-15] The Steam Deck and the demo iPad changed hands: the two people holding them swapped devices with each other.
54. [2025-04-15] The team that owns Egret moved and now shares a floor with Ridgeline.
55. [2025-04-15] Harrier has been handed over to Onyx.
56. [2025-04-15] Correction: on 2025-04-11 I told you this: "Farid is transferring to Kepler, effective today." I misspoke. That never happened, so please disregard it.
57. [2025-04-25] Whoever is holding the spare ThinkPad right now is the new DRI for Lark.
58. [2025-04-25] Advance notice. This is already decided but only takes effect on 2025-05-02, not before: "The project Leila is the DRI of received an extra 4K in budget."
59. [2025-04-28] Odette's birthday is in January.
60. [2025-04-28] Correction: on 2025-04-15 I told you this: "The team that owns Egret moved and now shares a floor with Ridgeline." I misspoke. That never happened, so please disregard it.
61. [2025-04-28] Remember the change that was scheduled for 2025-05-02, namely "The project Leila is the DRI of received an extra 4K in budget." It is off. Nothing changes on that day.
62. [2025-04-29] The DRI of Avocet just switched teams and is now on Pavel's team.
63. [2025-04-30] Dunlin has been handed back to the team that owned it before.
64. [2025-04-30] Egret's DRI has taken over as DRI of Avocet.
65. [2025-04-30] Whoever is DRI for Lark has moved over to Kepler.
66. [2025-04-30] Advance notice. This is already decided but only takes effect on 2025-05-05, not before: "Indigo has relocated to the same floor as Onyx."
67. [2025-05-06] Leila offered to take over as DRI of Osprey, but leadership said no, so the DRI stays the same.
68. [2025-05-06] Odette has picked up the Steam Deck.
69. [2025-05-06] Omar is the new DRI for Raven.
70. [2025-05-06] Correction: on 2025-05-03 I told you this: "Carmen has moved over to Borealis." I misspoke. That never happened, so please disregard it.
71. [2025-05-06] Lucas and Pavel have swapped teams.
72. [2025-05-06] 12K of Raven's budget went to contractors.
73. [2025-05-06] Whoever has the demo iPad and Hiro traded places, so each of them is now on the other's old team.
74. [2025-05-06] Please record this ahead of time. It becomes true on 2025-05-09 and not a day earlier: "Hugo is transferring to the team that owns Harrier, effective today."
75. [2025-05-11] Nikhil's birthday is in April.
76. [2025-05-11] Correction: on 2025-05-06 I told you this: "Lucas and Pavel have swapped teams." I misspoke. That never happened, so please disregard it.
77. [2025-05-17] Lars has taken over as DRI of Harrier.
78. [2025-05-17] Sofia just switched teams and is now on Ridgeline.
79. [2025-05-19] The DRIs of Osprey and Lark traded projects with each other.
80. [2025-05-22] Carmen has moved over to Harbor.
81. [2025-05-24] As of today, Nikhil is part of the team that Lark's DRI is on.
82. [2025-05-25] Ownership of Egret now sits with the team that owns Tern.
83. [2025-05-25] Sofia just switched teams and is now on Lucas's team.
84. [2025-05-25] Leila and Carmen have swapped teams.
85. [2025-05-27] The team that owns Tern has moved back to its previous floor.
86. [2025-05-27] Outside of work, Hiro is really into curling.
87. [2025-05-27] Belated update that I should have given you on 2025-05-18, which is when it happened: "Farid is transferring to the team that owns Dunlin, effective today."
88. [2025-05-27] Jonas is transferring to the team that Raven's DRI is on, effective today.
89. [2025-05-30] Osprey has been rebranded. The project is now called Falcon.
90. [2025-06-03] Sofia is returning to their previous team.
91. [2025-06-03] Harrier's budget has been reset to 190K.
92. [2025-06-03] As of today, Hiro is part of Indigo.
93. [2025-06-03] Belated update that I should have given you on 2025-04-22, which is when it happened: "Quartz and Ridgeline have swapped floors."
94. [2025-06-04] Jonas and Quinn have swapped teams.
95. [2025-06-08] Tariq's birthday is in August.
96. [2025-06-08] Dana and Lars traded places, so each of them is now on the other's old team.
97. [2025-06-10] Esme and Mei traded places, so each of them is now on the other's old team.
98. [2025-06-10] There was talk of Yara joining Quartz, but it fell through and Yara is staying put.
99. [2025-06-10] Advance notice. This is already decided but only takes effect on 2025-07-23, not before: "Raven's budget has been reset to 90K."
100. [2025-06-12] The DRI of Raven is returning to their previous team.
101. [2025-06-13] Lucas is allergic to peanuts.
102. [2025-06-13] I need to take something back. On 2025-06-04 I said: "Sofia just switched teams and is now on Lars's team." That was wrong and nothing of the sort happened.
103. [2025-06-13] I got something wrong on 2025-06-11, when I said: "Dana has moved over to Quartz." Please replace it with what really happened that day: "Priya is transferring to Quartz, effective today."
104. [2025-06-17] Falcon is back with the DRI it had before.
105. [2025-06-17] Ownership of Jacana now sits with the team Harrier belongs to.
106. [2025-06-17] Please record this ahead of time. It becomes true on 2025-07-07 and not a day earlier: "The demo iPad and the Kindle changed hands: the two people holding them swapped devices with each other."
107. [2025-06-24] Felix has moved over to Sofia's team.
108. [2025-06-24] The Kindle got passed along to the person holding the test Pixel.
109. [2025-06-24] Lark received an extra 10K in budget.
110. [2025-06-24] I got something wrong on 2025-06-19, when I said: "The survey drone is now with Felix." Please replace it with what really happened that day: "The survey drone got passed along to Hugo."
111. [2025-06-27] A move to floor 9 was floated for Borealis, but it is not happening.
112. [2025-06-27] Whoever is holding the demo iPad right now is returning to their previous team.
113. [2025-06-27] The project Tariq is the DRI of spent 6K of its budget on a user study.
114. [2025-06-27] I found a note I never passed on. It is dated 2025-06-07 and it took effect that day: "Lark gave up 15K of its budget, which went to Dunlin."
115. [2025-07-09] Anika just switched teams and is now on the team that Falcon's DRI is on.
116. [2025-07-13] Esme just switched teams and is now on Onyx.
117. [2025-07-13] Farid offered to take over as DRI of Dunlin, but leadership said no, so the DRI stays the same.
118. [2025-07-13] Belated update that I should have given you on 2025-07-02, which is when it happened: "The DRIs of Harrier and Avocet traded projects with each other."
119. [2025-07-13] Advance notice. This is already decided but only takes effect on 2025-07-19, not before: "From here on, Harrier is owned by Indigo."

**Question:** How many people are on Borealis right now?

**Answer format:** an integer

---

## H029

**Question date:** 2025-09-11

**Statements** (148; the date in brackets is the day of the conversation in which the user said it):

1. [2025-01-07] Quartz is one of our teams: Dmitri and Hiro. The team is based on floor 12.
2. [2025-01-07] Dynamo is one of our teams: Felix, Aiko and Priya. The team is based on floor 6.
3. [2025-01-09] Team Onyx consists of Mateo, Jonas and Tariq. They sit on floor 3.
4. [2025-01-09] Harbor is one of our teams: Lucas, Bruno, Anika and Hugo. The team is based on floor 13.
5. [2025-01-09] Team Atlas consists of Dana and Mei. They sit on floor 13.
6. [2025-01-12] Lars is originally from Cusco.
7. [2025-01-12] Team Juniper consists of Mirela, Odette and Yara. They sit on floor 7.
8. [2025-01-12] Outside of work, Aiko is really into trail running.
9. [2025-01-13] Team Pinnacle consists of Ingrid, Omar, Leila and Jamal. They sit on floor 7.
10. [2025-01-13] Mosaic is one of our teams: Sofia, Lars and Kwame. The team is based on floor 2.
11. [2025-01-13] Mateo currently has the Kindle.
12. [2025-01-19] Anika currently has the Quest headset.
13. [2025-01-19] Priya has a pet named Tofu.
14. [2025-01-22] The test Pixel is with Felix at the moment.
15. [2025-01-22] Dunlin is a project owned by Juniper. Mei is its DRI, and its budget is 100K.
16. [2025-01-22] Lark is a project owned by Atlas. Kwame is its DRI, and its budget is 180K.
17. [2025-01-25] Wren is a project owned by Pinnacle. Dmitri is its DRI, and its budget is 150K.
18. [2025-01-25] Outside of work, Mei is really into fencing.
19. [2025-01-26] Hiro currently has the Steam Deck.
20. [2025-01-26] Harrier is a project owned by Pinnacle. Dmitri is its DRI, and its budget is 200K.
21. [2025-01-26] Kestrel is a project owned by Quartz. Jamal is its DRI, and its budget is 120K.
22. [2025-01-28] Project Tern belongs to Quartz, with Mateo as DRI and a budget of 90K.
23. [2025-01-28] Project Heron belongs to Pinnacle, with Omar as DRI and a budget of 140K.
24. [2025-01-28] Jamal is allergic to soy.
25. [2025-02-13] The project Mei is the DRI of spent 15K of its budget on localization.
26. [2025-02-13] Jonas has taken over as DRI of Osprey.
27. [2025-02-13] As of today, Bruno is part of Atlas.
28. [2025-02-13] I found a note I never passed on. It is dated 2025-01-31 and it took effect that day: "Atlas and Quartz traded floors with each other."
29. [2025-02-14] Tern spent 12K of its budget on localization.
30. [2025-02-14] Lucas just switched teams and is now on the team that Tern's DRI is on.
31. [2025-02-14] Correction: on 2025-02-13 I told you this: "The project Mei is the DRI of spent 15K of its budget on localization." I misspoke. That never happened, so please disregard it.
32. [2025-02-18] Dmitri and Tariq traded places, so each of them is now on the other's old team.
33. [2025-02-18] Harrier and Dunlin have swapped DRIs.
34. [2025-02-18] Hugo has a pet named Sprout.
35. [2025-03-01] Wren and Raven have swapped DRIs.
36. [2025-03-01] Priya asked to borrow the test Pixel, but it was not available, so it did not change hands.
37. [2025-03-05] As of today, Jonas is part of Atlas.
38. [2025-03-05] Leila and Priya traded places, so each of them is now on the other's old team.
39. [2025-03-05] Ownership of Lark now sits with Quartz.
40. [2025-03-05] Scheduled change, effective 2025-03-11 and not before then: "Aiko's team is now based on floor 2."
41. [2025-03-14] Quartz has been dissolved and folded into Pinnacle. All of Quartz's people and projects now belong to Pinnacle.
42. [2025-03-14] This one slipped through. It already took effect back on 2025-03-03: "Juniper packed up and moved to floor 7."
43. [2025-03-14] Correction: on 2025-02-27 I told you this: "From here on, Dunlin is owned by Atlas." I misspoke. That never happened, so please disregard it.
44. [2025-03-16] The team formerly known as Dynamo now goes by Lumen.
45. [2025-03-16] Please record this ahead of time. It becomes true on 2025-06-17 and not a day earlier: "Jamal and Mei have swapped teams."
46. [2025-03-20] Felix is transferring to Atlas, effective today.
47. [2025-03-20] 30K was moved from Dunlin's budget to Kestrel's.
48. [2025-03-25] As of today, Felix is part of the team that Lark's DRI is on.
49. [2025-03-25] Onyx asked about relocating to floor 6, but the request was denied, so no move.
50. [2025-03-25] This one slipped through. It already took effect back on 2025-03-17: "Priya and Mei have swapped teams."
51. [2025-03-28] Kestrel's DRI is returning to their previous team.
52. [2025-03-28] The label printer is now with Tariq.
53. [2025-03-28] This one slipped through. It already took effect back on 2025-03-15: "Plover gave up 30K of its budget, which went to Dunlin."
54. [2025-03-31] As of today, whoever has the demo iPad is part of Harbor.
55. [2025-03-31] Ingrid is the new DRI for Heron.
56. [2025-04-05] The DRI of Raven has moved over to Jamal's team.
57. [2025-04-05] Lumen has moved back to its previous floor.
58. [2025-04-05] Scheduled change, effective 2025-04-21 and not before then: "From here on, Raven is owned by Sofia's team."
59. [2025-04-13] Priya and Odette have swapped teams.
60. [2025-04-13] Whoever is holding the Quest headset right now has moved over to Lucas's team.
61. [2025-04-15] Sofia offered to take over as DRI of Harrier, but leadership said no, so the DRI stays the same.
62. [2025-04-15] Please record this ahead of time. It becomes true on 2025-04-27 and not a day earlier: "Felix has gone back to the team they were on before."
63. [2025-04-23] Osprey's DRI has moved over to Lumen.
64. [2025-04-23] Onyx has been renamed. The team is now called Borealis.
65. [2025-04-23] Osprey gave up 25K of its budget, which went to Heron.
66. [2025-04-29] Whoever is holding the Quest headset right now just switched teams and is now on Yara's team.
67. [2025-04-29] The project formerly known as Osprey now goes by Jacana.
68. [2025-04-29] I found a note I never passed on. It is dated 2025-04-19 and it took effect that day: "5K was moved from Osprey's budget to Tern's."
69. [2025-05-05] Mei is transferring to Harbor, effective today.
70. [2025-05-05] Whoever is DRI for Wren has picked up the Kindle.
71. [2025-05-20] A new team called Fjord has been formed. It sits on floor 8.
72. [2025-05-20] Sofia just switched teams and is now on Fjord.
73. [2025-05-20] Correction: on 2025-05-12 I told you this: "Lars has picked up the Canon camera." I mixed things up. What actually happened that day is this: "Sofia has picked up the Canon camera."
74. [2025-05-20] Please record this ahead of time. It becomes true on 2025-06-06 and not a day earlier: "From now on, the DRI on Plover is Lars."
75. [2025-06-01] Felix has moved over to Juniper.
76. [2025-06-01] 30K of Raven's budget went to a user study.
77. [2025-06-01] I found a note I never passed on. It is dated 2025-05-22 and it took effect that day: "Omar is transferring to Fjord, effective today."
78. [2025-06-01] Remember the change that was scheduled for 2025-06-06, namely "From now on, the DRI on Plover is Lars." It is off. Nothing changes on that day.
79. [2025-06-11] The test Pixel is now with Felix.
80. [2025-06-11] Aiko just switched teams and is now on Mosaic.
81. [2025-06-11] Advance notice. This is already decided but only takes effect on 2025-08-29, not before: "Mosaic packed up and moved to floor 7."
82. [2025-06-14] A new team called Kepler has been formed. It sits on floor 11.
83. [2025-06-14] Odette just switched teams and is now on Kepler.
84. [2025-06-14] I found a note I never passed on. It is dated 2025-02-21 and it took effect that day: "Dunlin gave up 25K of its budget, which went to Wren."
85. [2025-06-14] I found a note I never passed on. It is dated 2025-05-30 and it took effect that day: "Leila is returning to their previous team."
86. [2025-06-15] Ingrid just switched teams and is now on Kepler.
87. [2025-06-15] Mateo has moved over to Kepler.
88. [2025-06-15] Please record this ahead of time. It becomes true on 2025-06-29 and not a day earlier: "10K of Jacana's budget went to a design agency."
89. [2025-06-15] Correction: on 2025-06-01 I told you this: "Felix has moved over to Juniper." I misspoke. That never happened, so please disregard it.
90. [2025-06-20] Plover spent 30K of its budget on a design agency.
91. [2025-06-20] Lars just switched teams and is now on the team that Dunlin's DRI is on.
92. [2025-06-20] Please record this ahead of time. It becomes true on 2025-06-25 and not a day earlier: "Heron's DRI has picked up the Quest headset."
93. [2025-06-20] Correction: on 2025-06-11 I told you this: "The test Pixel is now with Felix." I misspoke. That never happened, so please disregard it.
94. [2025-06-28] Borealis has relocated to the same floor as Pinnacle.
95. [2025-06-28] The DRIs of Heron and Raven traded projects with each other.
96. [2025-06-28] Harrier spent 30K of its budget on hardware.
97. [2025-06-28] Advance notice. This is already decided but only takes effect on 2025-07-14, not before: "Atlas is back on the floor it was on before."
98. [2025-06-30] Mei is returning to their previous team.
99. [2025-07-08] There was a proposal to hand Wren over to Harbor, but it was rejected, so ownership stays as is.
100. [2025-07-08] Advance notice. This is already decided but only takes effect on 2025-07-17, not before: "Plover received an extra 10K in budget."
101. [2025-07-08] I need to take something back. On 2025-06-28 I said: "Borealis has relocated to the same floor as Pinnacle." That was wrong and nothing of the sort happened.
102. [2025-07-10] Heron and Wren have swapped owning teams.
103. [2025-07-10] Felix's team is now based on floor 5.
104. [2025-07-10] Aiko asked to borrow the Kindle, but it was not available, so it did not change hands.
105. [2025-07-13] Omar is transferring to the team Wren belongs to, effective today.
106. [2025-07-13] Lark's budget was increased by 6K.
107. [2025-07-13] Harrier has been handed back to the team that owned it before.
108. [2025-07-18] There was talk of Jamal joining Pinnacle, but it fell through and Jamal is staying put.
109. [2025-07-18] I found a note I never passed on. It is dated 2025-05-26 and it took effect that day: "The Canon camera is now with Yara."
110. [2025-07-18] I need to take something back. On 2025-07-13 I said: "Lark's budget was increased by 6K." That was wrong and nothing of the sort happened.
111. [2025-07-21] Leila has gone back to the team they were on before.
112. [2025-07-28] Lars is transferring to Dana's team, effective today.
113. [2025-07-28] Outside of work, Dana is really into windsurfing.
114. [2025-07-28] Advance notice. This is already decided but only takes effect on 2025-09-16, not before: "Leila and Mei have swapped teams."
115. [2025-08-04] Bruno is transferring to Mateo's team, effective today.
116. [2025-08-04] Omar is allergic to pollen.
117. [2025-08-04] I got something wrong on 2025-07-30, when I said: "The label printer is now with Dana." Please replace it with what really happened that day: "The label printer is now with Leila."
118. [2025-08-04] Please record this ahead of time. It becomes true on 2025-08-12 and not a day earlier: "Wren spent 10K of its budget on an offsite workshop."
119. [2025-08-04] Fjord has been dissolved and folded into Harbor. All of Fjord's people and projects now belong to Harbor.
120. [2025-08-04] Advance notice. This is already decided but only takes effect on 2025-08-14, not before: "Sofia and Anika traded places, so each of them is now on the other's old team."
121. [2025-08-04] I got something wrong on 2025-07-25, when I said: "Kwame is the new DRI for Kestrel." Please replace it with what really happened that day: "Jamal has taken over as DRI of Kestrel."
122. [2025-08-04] Remember the change that was scheduled for 2025-08-12, namely "Wren spent 10K of its budget on an offsite workshop." It is off. Nothing changes on that day.
123. [2025-08-07] Omar offered to take over as DRI of Harrier, but leadership said no, so the DRI stays the same.
124. [2025-08-07] Please record this ahead of time. It becomes true on 2025-08-15 and not a day earlier: "As of today, Hugo is part of Odette's team."
125. [2025-08-07] Correction: on 2025-07-23 I told you this: "Kepler has relocated to floor 2." I mixed things up. What actually happened that day is this: "Kepler is now based on floor 3."
126. [2025-08-10] The project formerly known as Dunlin now goes by Petrel.
127. [2025-08-10] I found a note I never passed on. It is dated 2025-06-21 and it took effect that day: "The DRI of Dunlin and Sofia have swapped teams."
128. [2025-08-16] From now on, the DRI on Wren is Tariq.
129. [2025-08-16] Sofia is originally from Tromso.
130. [2025-08-16] Please record this ahead of time. It becomes true on 2025-09-14 and not a day earlier: "Kepler has relocated to floor 6."
131. [2025-08-16] Dana has moved over to the team that Wren's DRI is on.
132. [2025-08-16] This one slipped through. It already took effect back on 2025-08-08: "Kestrel received an extra 6K in budget."
133. [2025-08-16] This one slipped through. It already took effect back on 2025-08-12: "All projects that Lumen owns got an extra 20K each."
134. [2025-08-18] Lucas just switched teams and is now on Dmitri's team.
135. [2025-08-18] Please record this ahead of time. It becomes true on 2025-08-25 and not a day earlier: "Ownership of Heron now sits with Ingrid's team."
136. [2025-08-21] From now on, the DRI on Plover is Kwame.
137. [2025-08-21] Jamal asked to borrow the test Pixel, but it was not available, so it did not change hands.
138. [2025-08-21] Update on the advance notice for 2025-08-25 that I gave you earlier, namely "Ownership of Heron now sits with Ingrid's team." It has been cancelled and will not take effect.
139. [2025-08-21] Advance notice. This is already decided but only takes effect on 2025-09-20, not before: "Pinnacle and Borealis have swapped floors."
140. [2025-08-25] Plover and Heron have swapped DRIs.
141. [2025-08-25] Hiro is allergic to mustard.
142. [2025-08-25] The DRI role on Kestrel has gone back to the previous DRI.
143. [2025-08-25] This one slipped through. It already took effect back on 2025-08-02: "From now on, the DRI on Wren is Jamal."
144. [2025-08-25] Lucas's birthday is in February.
145. [2025-08-25] Belated update that I should have given you on 2025-02-25, which is when it happened: "Lucas and Jamal have swapped teams."
146. [2025-09-02] Odette is transferring to the team that owns Petrel, effective today.
147. [2025-09-09] The DRI of Heron just switched teams and is now on Pinnacle.
148. [2025-09-09] Whoever is DRI for Raven just switched teams and is now on Pinnacle.

**Question:** How many people are on Harbor right now?

**Answer format:** an integer

---

## H019

**Question date:** 2025-09-11

**Statements** (7; the date in brackets is the day of the conversation in which the user said it):

1. [2025-06-11] The test Pixel is now with Felix.
2. [2025-06-11] Aiko just switched teams and is now on Mosaic.
3. [2025-06-11] Advance notice. This is already decided but only takes effect on 2025-08-29, not before: "Mosaic packed up and moved to floor 7."
4. [2025-06-20] Plover spent 30K of its budget on a design agency.
5. [2025-06-20] Lars just switched teams and is now on the team that Dunlin's DRI is on.
6. [2025-06-20] Please record this ahead of time. It becomes true on 2025-06-25 and not a day earlier: "Heron's DRI has picked up the Quest headset."
7. [2025-06-20] Correction: on 2025-06-11 I told you this: "The test Pixel is now with Felix." I misspoke. That never happened, so please disregard it.

**Question:** Which floor is Aiko's team based on right now?

**Answer format:** an integer (the floor number)

---

## H001

**Question date:** 2025-07-28

**Statements** (16; the date in brackets is the day of the conversation in which the user said it):

1. [2025-02-09] From here on, Raven is owned by Quartz.
2. [2025-05-10] Bruno and Hugo have swapped teams.
3. [2025-05-10] Raven has been rebranded. The project is now called Egret.
4. [2025-06-03] Quartz has been renamed. The team is now called Harbor.
5. [2025-06-03] Ingrid has gone back to the team they were on before.
6. [2025-06-03] Update on the advance notice for 2025-06-08 that I gave you earlier, namely "Yara is transferring to Lars's team, effective today." It has been cancelled and will not take effect.
7. [2025-07-02] Curlew spent 6K of its budget on a security audit.
8. [2025-07-02] This one slipped through. It already took effect back on 2025-06-05: "Mateo has gone back to the team they were on before."
9. [2025-07-02] Scheduled change, effective 2025-08-10 and not before then: "Osprey and Condor have swapped owning teams."
10. [2025-07-04] The DRI of Egret is the new DRI for Shrike.
11. [2025-07-04] Belated update that I should have given you on 2025-06-23, which is when it happened: "Half of Egret's remaining budget was moved over to Curlew."
12. [2025-07-04] Belated update that I should have given you on 2025-06-27, which is when it happened: "As of today, Hugo is part of Garnet."
13. [2025-07-04] Scheduled change, effective 2025-08-07 and not before then: "Lark and Osprey have swapped owning teams."
14. [2025-07-24] Shrike has been handed over to Harbor.
15. [2025-07-24] This one slipped through. It already took effect back on 2025-07-21: "From here on, Lark is owned by the team Egret belongs to."
16. [2025-07-24] Please record this ahead of time. It becomes true on 2025-07-31 and not a day earlier: "Lars just switched teams and is now on the team that Shrike's DRI is on."

**Question:** Going by everything that has been scheduled so far, which team will own Condor at the end of 2025-08-10?

**Answer format:** one team name

---

## H037

**Question date:** 2025-08-09

**Statements** (30; the date in brackets is the day of the conversation in which the user said it):

1. [2025-01-16] Tern is a project owned by Nimbus. Keiko is its DRI, and its budget is 110K.
2. [2025-01-16] Raven is a project owned by Harbor. Hiro is its DRI, and its budget is 80K.
3. [2025-01-16] Odette is allergic to shellfish.
4. [2025-01-30] Jonas is the new DRI for Tern.
5. [2025-03-11] The team formerly known as Nimbus now goes by Ember.
6. [2025-03-11] Wren's budget was adjusted to exactly match Shrike's current budget.
7. [2025-03-11] The project that Mirela is DRI for received an extra 4K in budget.
8. [2025-04-26] Pinnacle is back on the floor it was on before.
9. [2025-04-26] Mei has taken over as DRI of Tern.
10. [2025-04-26] Mirela is originally from Galway.
11. [2025-05-03] The project formerly known as Wren now goes by Lark.
12. [2025-05-03] Mei has picked up the survey drone.
13. [2025-05-03] Scheduled change, effective 2025-05-09 and not before then: "Dana just switched teams and is now on the team that Raven's DRI is on."
14. [2025-05-10] From now on, the DRI on Tern is Mirela.
15. [2025-06-06] The DRI role on Tern has gone back to the previous DRI.
16. [2025-06-06] This one slipped through. It already took effect back on 2025-06-01: "Odette has picked up the Quest headset."
17. [2025-06-06] Advance notice. This is already decided but only takes effect on 2025-06-12, not before: "Keiko has gone back to the team they were on before."
18. [2025-06-27] Hugo has taken over as DRI of Lark.
19. [2025-06-27] Whoever has the test Pixel has moved over to Dana's team.
20. [2025-06-27] Please record this ahead of time. It becomes true on 2025-08-19 and not a day earlier: "As of today, Jacana's DRI is part of Hiro's team."
21. [2025-07-17] Felix is allergic to buckwheat.
22. [2025-07-17] Indigo no longer exists as a team: it was merged into Ember, and everyone and every project from Indigo is now part of Ember.
23. [2025-07-17] Scheduled change, effective 2025-07-27 and not before then: "The DRIs of Shrike and Tern traded projects with each other."
24. [2025-07-19] As of today, Jacana's DRI is part of Aiko's team.
25. [2025-07-19] The DRI of Lark has taken over as DRI of Tern.
26. [2025-07-19] Plover has been handed back to the team that owned it before.
27. [2025-07-19] I got something wrong on 2025-07-09, when I said: "Rosa is transferring to Cirrus, effective today." Please replace it with what really happened that day: "Odette is transferring to Cirrus, effective today."
28. [2025-07-20] Farid has taken over as DRI of Shrike.
29. [2025-07-20] Carmen's team has relocated to floor 6.
30. [2025-07-20] The project Farid is the DRI of spent 5K of its budget on hardware.

**Question:** How many different people have been DRI of Tern so far, counting the current one?

**Answer format:** an integer

---

## H030

**Question date:** 2025-08-09

**Statements** (2; the date in brackets is the day of the conversation in which the user said it):

1. [2025-05-14] Ingrid is originally from Porto.
2. [2025-05-14] Mei's team packed up and moved to floor 7.

**Question:** Where is Ingrid originally from?

**Answer format:** a short string

---

## H022

**Question date:** 2025-07-28

**Statements** (14; the date in brackets is the day of the conversation in which the user said it):

1. [2025-02-03] Osprey has been handed over to Mosaic.
2. [2025-02-22] Yara is the new DRI for Jacana.
3. [2025-02-22] Petrel and Osprey have swapped owning teams.
4. [2025-03-12] Condor has been handed over to Quartz.
5. [2025-03-12] Mei has taken over as DRI of Condor.
6. [2025-03-12] Ownership of Kestrel now sits with the team that owns Petrel.
7. [2025-03-12] Advance notice. This is already decided but only takes effect on 2025-07-13, not before: "All projects that Mosaic owns got an extra 10K each."
8. [2025-04-06] The project formerly known as Petrel now goes by Shrike.
9. [2025-04-06] Aiko has taken over as DRI of Jacana.
10. [2025-04-06] I got something wrong on 2025-03-29, when I said: "Quartz has relocated to floor 13." Please replace it with what really happened that day: "Quartz has relocated to floor 11."
11. [2025-04-06] Scheduled change, effective 2025-04-12 and not before then: "Whoever is DRI for Raven has moved over to Quinn's team."
12. [2025-04-09] Mateo has picked up the Steam Deck.
13. [2025-04-09] As of today, the DRI of Raven is part of Mosaic.
14. [2025-04-09] Update on the advance notice for 2025-04-12 that I gave you earlier, namely "Whoever is DRI for Raven has moved over to Quinn's team." It has been cancelled and will not take effect.

**Question:** Which team currently owns Kestrel?

**Answer format:** one team name

---

## H113

**Question date:** 2025-07-15

**Statements** (2; the date in brackets is the day of the conversation in which the user said it):

1. [2025-06-16] Tern has been handed over to Quartz.
2. [2025-06-16] Harrier's budget was adjusted to exactly match Avocet's current budget.

**Question:** Who (which team) owns Tern right now?

**Answer format:** one team name

---

## H024

**Question date:** 2025-07-15

**Statements** (10; the date in brackets is the day of the conversation in which the user said it):

1. [2025-04-15] The Steam Deck and the demo iPad changed hands: the two people holding them swapped devices with each other.
2. [2025-04-15] The team that owns Egret moved and now shares a floor with Ridgeline.
3. [2025-04-15] Harrier has been handed over to Onyx.
4. [2025-04-15] Correction: on 2025-04-11 I told you this: "Farid is transferring to Kepler, effective today." I misspoke. That never happened, so please disregard it.
5. [2025-04-28] Odette's birthday is in January.
6. [2025-04-28] Correction: on 2025-04-15 I told you this: "The team that owns Egret moved and now shares a floor with Ridgeline." I misspoke. That never happened, so please disregard it.
7. [2025-04-28] Remember the change that was scheduled for 2025-05-02, namely "The project Leila is the DRI of received an extra 4K in budget." It is off. Nothing changes on that day.
8. [2025-06-17] Falcon is back with the DRI it had before.
9. [2025-06-17] Ownership of Jacana now sits with the team Harrier belongs to.
10. [2025-06-17] Please record this ahead of time. It becomes true on 2025-07-07 and not a day earlier: "The demo iPad and the Kindle changed hands: the two people holding them swapped devices with each other."

**Question:** Who (which team) owns Jacana right now?

**Answer format:** one team name

---

## H017

**Question date:** 2025-09-11

**Statements** (4; the date in brackets is the day of the conversation in which the user said it):

1. [2025-07-04] The test Pixel and the Canon camera changed hands: the two people holding them swapped devices with each other.
2. [2025-07-18] There was talk of Jamal joining Pinnacle, but it fell through and Jamal is staying put.
3. [2025-07-18] I found a note I never passed on. It is dated 2025-05-26 and it took effect that day: "The Canon camera is now with Yara."
4. [2025-07-18] I need to take something back. On 2025-07-13 I said: "Lark's budget was increased by 6K." That was wrong and nothing of the sort happened.

**Question:** Who is holding the test Pixel right now?

**Answer format:** one person's name

