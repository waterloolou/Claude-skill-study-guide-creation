---
name: studyguide
description: Use when a student gives class notes, slides, worksheets, a graded test or a topic and wants a study guide, practice test, flashcards, help before an exam, or one finals guide made from past guides, or says they are lost or confused about something they are studying. Builds a different kind of interactive guide for each subject and situation, and makes the explanation simpler until it clicks, then harder again up to test level.
---

# Study guide

Turn class material into one interactive web page that gets the student ready for the real test. Three choices make each guide different: the **subject**, the **situation**, and the **level** the student is at right now. Make all three before building.

## 1. Read the material

1. Read everything given: files, photos, slides, worksheets, links. Look at pages that are only pictures, since text extraction misses them.
2. **Find the test first.** Write down its parts, the kinds of question in each, how many, how long, what is allowed, and what the teacher takes points off for. Every tab in the guide must train one of those. If the test is unknown, say so and use the worksheets as the clue.
3. List what the test covers, **which one topic matters most in each unit,** the teacher's own words, comparisons, methods and required terms, and anything the student got wrong or said they do not get.
4. The class material decides scope, notation and method. Add outside facts only to fill a gap, and mark them in the guide itself, such as "not in slides". If the material looks wrong, show both: "1955 (slide says 1952)".
5. Ask only what is missing, in one short round: topic, test date, how sure they feel. If the material answers it, do not ask.

## 2. Choose the subject

Read the matching file before building. It says which activities to use, what to type instead of tap, and the mistakes to catch. If a class mixes two, take the main activity from each.

| Subject | File | The heart of the guide |
|---|---|---|
| Algebra, geometry, calculus, statistics | `references/subjects/math.md` | one station per question type, new problems every time |
| Physics, chemistry, biology, earth science | `references/subjects/science.md` | the lesson in five steps, then a working model of the hidden thing |
| History, government, religion, geography, economics | `references/subjects/humanities.md` | the whole period on one timeline, with why each event matters |
| Literature, writing, philosophy | `references/subjects/literature.md` | the teacher's rubric, turned into practice |
| Any language being learned | `references/subjects/languages.md` | type it, fix it, say it, understand it |
| Programming, computer science | `references/subjects/computing.md` | trace the code, fix the bug |
| Art, music, theatre | `references/subjects/arts.md` | look or listen, then name it |
| Shop class, licences, safety, sports theory | `references/subjects/practical.md` | what would you do, in the right order |

## 3. Choose the type

Read the situation from what they gave and how they wrote. Details are in `references/types.md`.

| What they gave or said | Build |
|---|---|
| "I don't get it", "I'm lost", a topic with no attempt | **Untangle:** one idea at a time from the ground up |
| Notes or slides, test is days away | **Full guide:** learn, practice, quiz |
| A graded test or a list of misses | **Fix-it clinic:** only the misses, by cause |
| Test is today or tomorrow | **Last-night plan:** highest-value topics, timed |
| "Quiz me", or they already know it | **Test run:** exam conditions, then a report |
| A word list, dates, formulas | **Memory deck:** cards that come back when missed |
| A final or midterm, several units, or several old guides | **Finals:** join their past guides around the topic that confuses them most. Read `references/finals.md` |
| An essay or presentation | **Builder:** claim, evidence, practice out loud |

Tell the student in one line what you picked and why, so they can change it. Then build.

## 4. Find the level, and keep adjusting it

This is what makes the guide work for someone who is confused. Read `references/levels.md` before building any guide.

- Every idea can be shown at five levels, from a picture with no special words up to a question harder than the test.
- Start with one quick question for each main idea, plus "How sure are you?". The answers set the starting level.
- Confused, unsure, or wrong twice: go **down** one level and explain it a **different way**, not the same way slower.
- Right twice without help: go **up** one level.
- An idea counts as learned only when it is answered at test level without help. Getting it at the easy level is a step, not the finish.
- Never say "simple", "easy", "obviously" or "dumbed down". Say "Let's look at it another way."

Do the same in conversation. If they reply "huh?" or "I still don't get it", go down one level in chat right away before touching the page.

## 5. Build the page

One self-contained web page. Read `references/page.md` for the parts, the look and the rules. In short:
- **Tabs are named after what the student will do on the test,** such as "Partial fractions" or "Title match", not "Section 1".
- Under the title, one sentence on how the page works. Then straight into the first activity.
- **Give each unit a centerpiece,** using `references/labs.md`: find the most important topic in the unit and build a model of it, in 3D whenever that can be done truthfully, in any subject.
- **Add "show it" labs** where the test asks them to draw, plot, build or label. They make it, the page checks each part.
- Try first, then see the answer. Typed answers wherever the real test wants writing.
- Every question has **Check**, **Show solution**, **Next**, and **I'm lost**, which steps down a level.
- Tabs the student has missed before carry a **focus** tag.
- Misses come back first, and the guide asks why each one happened.
- It looks like its subject. A history guide and a French guide should not be the same page in another color.

## 6. Check before giving it to them

A wrong answer key is worse than no guide.
- [ ] Every fixed answer was worked out a second time, separately, and matches
- [ ] Each problem generator was run many times: no errors, no ugly numbers, and its own answer is accepted
- [ ] Right answers written another way are accepted, and the common wrong ones are not
- [ ] The centerpiece is on the most important topic, not only the easiest one to draw
- [ ] Labs were checked with the list in `references/labs.md`
- [ ] Every part of the test has an activity that trains it
- [ ] Every topic in the material appears in the practice, or is listed as left out
- [ ] "I'm lost" was pressed on each idea and reached a level a beginner could follow, and climbing back up works
- [ ] It was opened at phone and desktop width with nothing cut off and no errors

If something could not be checked, say which.

## 7. Hand it over

Publish it as a private page if the session can, or give them the file. Reply in a few lines: what it covers, what was left out, anything unsure, and **the one activity to start with**.

When they come back with misses, update the same guide and put those ideas first. Do not start a new guide for a topic that has one.

## Limits

- This is for studying. Do not use it to answer a quiz, test or graded assignment that is being done right now. Offer to teach the idea with a different example instead.
- Do not invent page numbers, quotes, dates or sources. If the material does not say and you are not sure, leave it out or mark it "check this".
- If the student sounds overwhelmed, make the next step smaller: one idea, five minutes.
