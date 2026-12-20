# Sem 7 AIML Exam Prep: Start Here

## 🎯 End goal (never lose sight of this)
Finish every subject's **80/20 syllabus 1–2 days before its exam**, so the last day is pure revision + a mock.
Anything that doesn't serve this goal → answer it in 2 lines and come back to the current topic.

## Session protocol (Claude follows this every time)
**Start:** read `tracker.md` → the 📍 NOW block → that subject's file. Run 5 min of rapid-fire on the topics due in the "Revision queue".
**Per topic:** teach → game round → write the skeleton + score + weak spots into the files **immediately** (not at the end).
**End / before compact:** update the 📍 NOW block (where we stopped, what's next). After a compact, those files are the truth, not the chat summary.
**Drift guard:** if Meet goes off-topic → short answer → "chalo wapas, we're on topic X".

## Which chat for what
- **1 chat = 1 subject.** Once IES is done, open a new chat for OB ("tracker padho, OB shuru"). A fresh chat costs nothing because all the state is in the files.
- Inside a subject, compacting after each topic is fine, since the files get updated after every topic.

## Teaching contract (how to teach)
1. **Notes = boss (70–80%).** Facts, definitions, lists and diagrams come from the notes in `sources/` (NotebookLM style). The exam answer should match the notes.
2. **Base-building (20–30%).** Anything the notes don't explain well, or that needs foundation, comes from Claude's own understanding or from GFG, in simple words.
3. **Mark the source on every point:** `[N]` = from the notes, `[B]` = Claude's base/explanation, `[GFG]` = GeeksforGeeks. That way it's always clear what to write in the exam ([N]) and what's only for understanding ([B]).
4. **Alakh-sir style:** story or desi analogy first → then the visual (ASCII diagram / flow / table) → then the exam language. Hinglish, plain words, not bookish.
5. **If something doesn't click** → a new analogy, a different angle, a smaller example. Same explanation louder doesn't count.
6. **Quiz = exam-style questions.** Analogies are only for building the concept. The game-round questions should be in the actual exam format: 2-mark one-liners (Q1 style), 7-mark "explain/differentiate/apply algorithm", numerical/trace (OPEN-CLOSED tables). _(Meet's feedback, 10 Dec)_
7. **Never make anything up.** If something isn't in the notes and Claude isn't sure, say so straight.
8. **PYQ + flip rule (Meet, 15 Dec):** don't rely on the PYQ alone. Examiners flip to the sibling topic (BFS came → DFS next), so prep the PYQ topic AND its flip. Check every PYQ / pre-univ paper Meet sends for repeat signals.
9. **Weak English → short memorizable definitions (Meet, 17 Dec):** give a 1-line *italic* definition to memorize, a mnemonic for every list, and a diagram/table for every answer. Answer formula: definition → diagram/table → bold headings + 1 simple line + example → 1-line conclusion.
10. **Crash mode works when time is short (OB, 17 Dec):** skip quizzes if Meet says "continue"; cover a whole unit per message as definitions + lists + diagrams; triage which questions to attempt from the paper pattern.
11. **Mock rounds (Meet, 19 Dec):** 10 questions in exam wording, each with a ✅ checklist of what the answer must contain; Meet writes, Claude marks per question (✅ right / ❌ wrong or missing); wrong/missing points come back in a NEW form next round; a new round excludes topics already asked; 2–3 rounds. Questions ranked by probability (pre-univ + syllabus names + flip), stated as an estimate.
12. **Meet's answer-writing habits to fix (Cyber mock, 19 Dec):** writes table *headers* without values; skips diagrams/examples/conclusion; misses the exact part asked; 2-mark answers too long (keep 4–6 lines).
13. **Syllabus only from Meet (19 Dec):** never "confirm" a syllabus from the web; other colleges' syllabi differ. Web is fine for notes/explanations, not for scope.

## Study loop (per topic, ~30–45 min)
1. **Kahani** (2–3 lines): what it is and why it exists
2. **Visual**: diagram/flow/table, the thing that gets drawn in the exam too
3. **Exam skeleton**: headings + keywords, saved into the subject file
4. **Game round** (one of these):
   - ⚡ **Rapid-fire**: 10 one-liners
   - 🎯 **Predict**: "what happens if X?"
   - 🕵️ **Galti pakdo**: Claude writes a wrong answer, Meet catches the mistake
   - 📝 **Exam mode**: a real PYQ, write the outline in 5 min, Claude marks it out of 7
5. **Log**: score + weak spots → tracker

## Revision system (works even on low days)
- **Spaced repetition:** each topic comes back as rapid-fire on **D+1, D+3, and exam eve**. Its queue lives in `tracker.md`.
- **Low day (1–2 hr only):** no new topic, or at most one P0. Clear the revision queue + do 1 exam-mode question.
- **Exam eve:** read only the "Answer skeletons" section of the subject file. That's the 1-hour revision notes.

## Folder map
```
college/
├── README.md        ← this file: goal + rules + method
├── skills.md        ← installed skills/tools (always ask before using)
├── tracker.md       ← 📍 NOW, datesheet, roadmap, progress, revision queue, log
├── subjects/
│   ├── 1-ies.md  2-ob.md  3-cyber.md  4-blockchain.md  5-ipr.md
│   │   (each: pattern → sources → 80/20 list → answer skeletons → weak spots)
└── sources/         ← raw notes text, grep-able (ies-*.txt, ob-notes.txt)
```

## Paper pattern (confirmed from the IES 2025 paper; other subjects likely the same)
3 hr, 70 marks · Q1 compulsory 7×2 = 14 · then one question each from Sections A/B/C/D = 4×14 = 56.
**Strategy:** in every section, one question really well, plus the second at outline level.
