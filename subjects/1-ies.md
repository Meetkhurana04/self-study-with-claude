# Intelligent & Expert System (IES): Paper 11678, exam Mon 15 Dec, 2–5 PM

## Exam pattern (official, from the syllabus PDF)
9 questions. Q1 compulsory: 7 parts × 2 marks, spread across all units. Then 2 questions per unit (14 marks each, OR between them); answer **one from each unit**.
→ **Section A = Unit I, B = Unit II, C = Unit III, D = Unit IV**.

## Evidence (what we're basing predictions on)
| Paper | Weight | What it tells us |
|---|---|---|
| GU university 2025 (`sources/ies-pyq-2025.txt`) | 🔥🔥 | Every question = a syllabus line, nearly word-for-word. It shows the examiner's style, not this year's questions |
| Dronacharya pre-univ, 21 Nov 2026 (`sources/ies-preuniv-2026.txt`) | ⚪ | A copy of the 2025 paper, so **not a separate data point** (2025 + pre-univ = just 1 data point). The 2026 university paper will be new |
| KUK 2021 "Expert Systems" (different syllabus) | 🔥 | Weak signal only: **minimax + alpha-beta** and **DFS algorithm** got asked; "problems in planning" (= pitfalls) |
| Syllabus (`sources/ies-syllabus.txt`) | 🔥🔥🔥 | Untested lines in it = "due" topics: **minimax/alpha-beta/game trees, AO\*, MRP II, AI programming** |

**Conclusion:** the question pool is NOT fixed. The base of the plan is the **syllabus lines**; the papers only show how those lines get turned into questions. Tier 1 covers the syllabus lines themselves (not just those questions), and the untested lines (minimax/alpha-beta) have also moved into Tier 1.

## Syllabus (full text: `sources/ies-syllabus.txt`)
- **Unit I:** AI programming; blind search (BFS, DFS); heuristic (hill climbing, best-first, A*, AO*); game trees, minimax, alpha-beta. Intro to ES: architecture, representation & organization of knowledge, characteristics, types of problems.
- **Unit II:** ESDLC (problem selection, prototype construction, formalization, implementation, evaluation); KA (knowledge engineer, cognitive behaviour, acquisition techniques); problems (difficulties, pitfalls in planning, dealing with domain experts, during development).
- **Unit III:** ES tools: KR techniques, knowledge engineering, system-building aids, support facilities, stages of development. Building an ES: development, tool selection, acquiring knowledge, building process.
- **Unit IV:** Justification, structure, knowledge sources; expert KA; ES languages; shells/tools; AI in CAD, CAPP, process selection, GT, MRP II, adaptive control, robotics, process control, fault diagnosis, failure analysis.

## 🧩 Mega-topics (topics from different units merged together)
Base = **syllabus lines** (the 2026 university paper will be new). Rule: in every unit, cover enough lines that **whatever 2 questions come, at least one is fully doable**.

### Tier 1: CORE (80%+ guaranteed), ~14.5 hr
| # | Mega-topic | Merged from | Syllabus lines covered | Why chosen | Notes? | Hr | Status | Conf |
|---|---|---|---|---|---|---|---|---|
| M1 | **Search**: blind vs heuristic, BFS, DFS (algorithm + example), hill climbing (local max/plateau/ridge), best-first, A* (f=g+h) | I | blind search, heuristic search | Q2 (14) + Q1a/c in 2025. Strongest notes; diagram/example = easy marks. KUK also asked the DFS algorithm | ✅ | 2.5 | ✅ 12 Dec | 3 |
| M9 | **Minimax + alpha-beta** (game tree, cutoff example) + AO\* one-pager | I | game trees, minimax, alpha-beta, AO\* | Never asked in 2025, so it's the **"due" line**. If the new examiner changes Unit I, this is the most likely pick; KUK asked it too | ✅ | 1.5 | ✅ 12 Dec (AO\* quiz pending) | 2 |
| M2 | **ES core**: definition, characteristics, problem types + examples, architecture diagram (KB/working memory, inference engine fwd/bwd chaining, explanation how/why, KA module, UI), justification, structure, knowledge sources | I + IV | ES intro (all of it), justification, structure, knowledge sources | **One diagram, two units.** Unit I "architecture" = Unit IV "structure". Q3 + Q8a + Q1d | ✅ | 2 | ✅ 13 Dec (7.5/11) | 2 |
| M5 | **KR techniques**: rules, frames, semantic nets, decision trees (+ pros/cons, examples) | III + I | KR techniques, representation & organization | Short + visual. Q6a + Q1b + half of Q3a | 🟠 | 1.5 | ✅ 13 Dec (8/11) | 2 |
| M3 | **ESDLC = development process = building process**: problem selection → prototype → formalization → implementation → evaluation (+ notes version: identification → conceptualization → formalization → implementation → testing) | II + III | ESDLC, stages of development, ES development, building process | Unit II's "ESDLC" and Unit III's "stages / building process" are **the same answer**: 4 syllabus lines, one topic | 🟠 | 1.5 | ⬜ | 0 |
| M4 | **Knowledge acquisition mega**: KA def, knowledge engineer (role, duties), knowledge engineering, domain expert vs KE, cognitive behaviour, KA techniques compared | II + III + IV | KA, KE, cognitive behaviour, techniques, acquiring knowledge, knowledge engineering, expert KA | **5 syllabus lines across 3 units** and 5 places in the 2025 paper. The most-asked topic there is | 🔴 | 2.5 | ✅ 13–14 Dec (8.5/11) | 2 |
| M6 | **Tools**: shells (EMYCIN, CLIPS…), languages (LISP, Prolog = "AI programming" too), system-building aids, support facilities, tool selection | III + IV (+I) | ES tools, building aids, support facilities, tool selection, languages, shells | **6 lines across 3 units.** List-based, learn it once | 🔴 | 1.5 | ✅ 14 Dec (self-studied in detail) | 2 |
| M8-lite | **Applications quick-sheet**: 3–4 lines each on CAD, CAPP, process selection, GT, MRP II, adaptive control, robotics, process control, fault diagnosis, failure analysis | IV | AI applications (all) | **Fresh-paper risk:** the new examiner could build both Unit IV questions from applications. Plus Q1g. A short version of each = safety | 🔴 | 1.5 | 🟡 taught 14 Dec | 1 |

**Coverage with Tier 1:** Unit I → every line ✅ · Unit II → ESDLC + KA lines ✅ (only pitfalls left) · Unit III → every line ✅ · Unit IV → every line ✅ (applications at lite depth).
So **whatever 2 questions come in a unit, at least one is fully doable** → realistic **80–85%**.

### Tier 2: 90+ zone, ~3 hr
| # | Topic | Why Tier 2 |
|---|---|---|
| M7 | **Pitfalls** (planning, dealing with domain experts, during development) | The only Unit II line left. In a fresh paper it's likely one of Unit II's two questions has ESDLC/KA, which we have. This topic just turns that into a choice. KUK asked it too |
| M8-full | Applications in depth (examples + diagrams, 7-mark answers) | Lite gets you through; full = better marks on Q9 |
| AO\* deep | Worked AND-OR graph example | One-pager is in M9; a numerical-style question would need this |

### ❌ Skip completely
| Topic | Why skip |
|---|---|
| CSP, cryptarithmetic | Not in the syllabus. Drive has decks for them, but they won't be asked |
| Bayes, certainty factor, Dempster-Shafer, probability | Not in the syllabus. They're from another course's notes (`ies-unit5-expert-systems` second half) |
| Blackboard system, TMS, Prolog code | Not in the syllabus |

## Per-unit plan
| Unit | Our choice / safety logic | Mega-topics | Hr | Safety |
|---|---|---|---|---|
| I (Sec A) | All lines covered, so any question is doable | M1 + M9 + M2 | ~6 | 🟢🟢 |
| II (Sec B) | ESDLC + KA covered, which is 2 of the 3 lines | M3 + M4 (+M7 Tier 2) | ~4 | 🟢 |
| III (Sec C) | All lines covered, mostly reuse | M5 + M6 (+M3/M4 reuse) | ~3 | 🟢🟢 |
| IV (Sec D) | Structure/KA/languages are reuse; applications lite | reuse + M8-lite | ~1.5 | 🟢 |

**Real 80/20:** relative to the notes' total volume, we're studying ~45%. But that 45% covers **every syllabus line except pitfalls**.

## Study order (dependencies first)
M1 → M9 → M2 → M5 → M3 → M4 → M6 → M8-lite → (Tier 2) M7 → M8-full → AO\* deep
M2 before M5 because the architecture uses the "KB" idea, and M3 before M4 because KA is a phase of ESDLC.

## Mock plan (14 Dec)
1. The 2025 paper (= pre-univ), 3 hr
2. **Predicted 2026 paper**: Claude sets it with the untested lines mixed in (minimax/alpha-beta, MRP II, pitfalls, knowledge engineering). This is the real test

## Sources
- Unit I search: `ies-u2-search-technique`, `-problem-solving-methods`, `-best-first-search`, `-hill-climbing`, `-ao`, `-alpha-beta`, `-alpha-beta-pruning`
- ES intro / architecture / phases: `ies-unit5-expert-systems` (first half only)
- KR: `ies-ai-ppts`, `ies-ai-and-expert-systems` (another course, truncated)
- Units II–IV (M3/M4/M6/M7/M8): notes are thin, so `[B]` = Waterman, *A Guide to Expert Systems* structure (the syllabus wording comes from it) + GFG. **Ask Meet for class notes.**
- Drive extras not yet extracted: `UNIT 2/class notes.pdf` (18MB), `Text-Book-AI.pdf` (18MB)
- Grep tip: Drive escapes symbols, so use `grep -F 'A\*'`

## Answer skeletons
_(we fill these in together during study, one mega-topic at a time. Exam-eve revision is just this section)_
<!-- Format per topic:
### M# Topic name (PYQ: Q2b 2025, pre-univ Q2b) · Conf X
**Analogy:** one line
**Diagram:** ASCII / "draw: ..."
**Exam points:** [N] point 1 · [N] point 2 · ... (write these in the exam)
**Base:** [B]/[GFG] points for understanding only
-->

### M1-a Blind vs Heuristic search (2025 Q2a, Q1c) · Conf 0
**Analogy:** blind = a new city, no Google Maps, you check every gali · heuristic = a chaiwala points "that way, ~2 km", a hint that may not be perfect but saves time
**Exam points (table, 7 marks: 6–7 rows + 1 example each):**
| Basis | Blind / Uninformed | Heuristic / Informed |
|---|---|---|
| Domain knowledge | None: only knows how to traverse + goal test [N] | Uses domain knowledge / problem info [N] |
| Guidance | Brute force, checks nodes one by one [N] | Guided by heuristic function h(n) = estimated cost to goal [N] |
| Efficiency | Slow, more time & memory | More efficient, good for large search spaces [N] |
| Solution | Finds a solution if one exists (BFS) | "Good solution in reasonable time", not always the best [N] |
| Examples | BFS, DFS, uniform cost, depth-limited, IDDFS, bidirectional [N] | Best-first (greedy), A\*, AO\*, hill climbing [N] |
| Problem size | Small problems | Complex problems, e.g. travelling salesman [N] |
**Heuristic def (Q1c, 2 marks):** a function h(n) that estimates how close a state is to the goal; finds the most promising path; not always optimal but fast [N]. Example: 8-puzzle h(n) = no. of misplaced tiles [B]; maps: straight-line distance to the city [B].
**Admissible:** h(n) ≤ h\*(n), where h\* = the TRUE (actual) optimal cost [N, wording corrected: the notes wrongly call h\* "estimated"]

### M1-b BFS vs DFS (2025 Q1a, Q2b) · Conf 0
**Analogy:** BFS = stone in a pond → ripples spread layer by layer; queue = canteen line (FIFO) · DFS = maze, keep a hand on one wall, go deep, backtrack at the dead end; stack = pile of plates (LIFO)
**Diagram (draw this):**
```
          S          L0
        /   \
       A     B       L1
      / \     \
     C   D     G*    L2   (G = goal)
     |
     E               L3
BFS: S A B C D G      → found at the shallowest level, shortest path S-B-G
DFS: S A C E ✗ D ✗ B G → goes deep, backtracks
```
**Exam table (Q1a: any 4 rows):**
| Basis | BFS | DFS |
|---|---|---|
| Data structure | Queue, FIFO [N] | Stack, LIFO [N] |
| Order | Level by level, all neighbours first [N] | One path to max depth, then backtrack [N] |
| Shortest path | Yes, gives the minimal-step solution, optimal [N] | No, non-optimal [N] |
| Memory | High, stores a whole level: O(b^d) [N] | Low, stores only the current path: O(bm) [N] |
| Time | O(b^d) [N] | O(b^m), m = max depth [N; the notes' "O(n^m)" is a typo] |
| Complete | Yes [N] | Not always, can get into infinite loops in deep/infinite trees [N] |
| Best for | Goal near the root [N] | Goal deep; games/puzzles [N] |
(b = branching factor, d = depth of the shallowest goal, m = max depth)

### M1-c Hill climbing · Conf 2
**Analogy:** climbing a hill in fog: you only see one step around you; keep stepping uphill until no step goes higher
**Def [N]:** a local search / greedy algorithm that keeps moving to the neighbour with a better value (heuristic) and stops when no neighbour is better. It doesn't backtrack and keeps no search tree.
**Algorithm [N]:** 1. Evaluate the initial state; if it's the goal, stop. 2. Loop: apply an operator to get a new state. 3. If the new state is the goal, stop; if it's better than the current one, make it current; else try another operator. 4. Stop when no operator gives a better state.
**Types [B]:** Simple (take the first better neighbour) · Steepest-ascent (check all neighbours, take the best) · Stochastic (random better neighbour)
**Problems [N] + remedies [B]:**
| Problem | Meaning | Remedy |
|---|---|---|
| Local maximum | a peak higher than its neighbours but lower than the global max | backtracking / random restart |
| Plateau | flat area, all neighbours have the same value, so no direction | big random jump |
| Ridge | higher area that can't be reached with single moves (a slope in the diagonal direction) | move in several directions at once |
**Pros:** little memory, fast, good for optimisation · **Cons:** not complete, not optimal, gets stuck

### M1-d Greedy Best-First search · Conf 2
**Def [N]:** expands the node that looks closest to the goal; **f(n) = h(n)** [the notes' "g(n)" is a typo]. Uses a priority queue (OPEN sorted by h) + CLOSED list.
**Algorithm (7 steps) [N]:** 1. Put the start in OPEN. 2. If OPEN is empty → fail. 3. Remove the node n with the lowest h, put it in CLOSED. 4. Expand n, generate successors. 5. If a successor is the goal → return success. 6. Else, if it's not in OPEN/CLOSED, compute h and add it to OPEN. 7. Go to step 2.
**Worked example:** edges S–A, S–B, A–C, A–D, B–E, B–F, E–G · h: S12 A9 B7 C6 D4 E5 F8 G0
OPEN: S12 → expand S: B7, A9 → expand B: E5, F8, A9 → expand E: G0 → **path S→B→E→G**
**Not optimal:** looks only at h (the distance left), ignores the cost already paid (g), so it can pick a path that looks short but is expensive (see the M1-e example: greedy picks a cost of 11, A* finds 6).
**Completeness:** the decks contradict each other → don't write a claim about it in the exam.

### M1-e A* search · Conf 3 (quiz 9.5/11)
**Analogy:** Ola fare = km already travelled (g) + estimated km left (h)
**Formula [N] (ALWAYS write this):** **f(n) = g(n) + h(n)**: g(n) = actual cost from the start to n; h(n) = estimated cost from n to the goal; f(n) = estimated total cost of the cheapest path through n. A* = UCS (g) + Greedy (h).
**Algorithm [B]:** 1. OPEN={S}, g(S)=0, f(S)=h(S), CLOSED={}. 2. If OPEN is empty → fail. 3. Remove the lowest-f node n → CLOSED. 4. If n is the goal → return the path (**goal test when the node is REMOVED, not when it's generated**). 5. For each successor m: g(m)=g(n)+cost, f(m)=g(m)+h(m); add m to OPEN, or update it if the new f is lower. 6. Go to 2.
**Worked example:** S–A=1, S–B=4, A–G=10, B–G=2 · h: S5 A1 B2 G0
| Step | Expand | OPEN | CLOSED |
|---|---|---|---|
| 0 | – | S(5) | – |
| 1 | S | A(1+1=2), B(4+2=6) | S |
| 2 | A | B(6), G(11) | S,A |
| 3 | B | G(6) ← updated from 11 | S,A,B |
| 4 | G = goal | | S,A,B,G |
A*: S→B→G, cost 6 ✅ · Greedy: S→A→G, cost 11 ❌
**Properties:** complete; **optimal if h is admissible: h(n) ≤ h\*(n), i.e. it never overestimates the true cost**; time O(b^d); drawback: high memory (keeps every generated node).
| | Greedy | A* |
|---|---|---|
| f(n) | h(n) | g(n)+h(n) |
| Optimal | No | Yes (admissible h) |

### M9-a Minimax + Alpha-beta pruning (pre-univ U-I Q1(i) 7M "Minimax with alpha-beta cutoff"; syllabus line) · Conf 1
**Analogy:** chess: I (MAX) pick the move that's best for me, and assume the opponent (MIN) always replies with the move that's worst for me. Alpha-beta = "I already have a sure deal of 3, so if the other branch can give at most 1, why bother looking at the rest of it?"
**Minimax def [N]:** a decision-making algorithm for two-player games. MAX tries to maximise the score, MIN tries to minimise it. It uses DFS down to the terminal nodes, applies the utility function, then backs the values up: a MAX node takes the max of its children, a MIN node takes the min.
**Algorithm [N]:** 1. Generate the game tree. 2. If the node is a leaf → return its utility value. 3. MAX node → return the max of minimax(children). 4. MIN node → return the min of minimax(children). 5. The root picks the move with the best value.
**Minimax example [N]:** A(MAX) → B, C (MIN) → D, E, F, G (MAX) → leaves D(-1,4) E(2,6) F(-3,-5) G(0,7)
D=4, E=6, F=-3, G=7 → B=min(4,6)=4, C=min(-3,7)=-3 → **A=max(4,-3)=4**
**Properties [B]:** complete (finite tree) · optimal (vs an optimal opponent) · time O(b^m) · space O(bm) · drawback: too slow for big games (chess) → alpha-beta
**Alpha-beta [N]:** an optimisation of minimax that gives the **same result** but prunes branches that can't affect the final decision.
- **α** = best (highest) value found so far for MAX; initial **-∞**; only MAX updates α
- **β** = best (lowest) value found so far for MIN; initial **+∞**; only MIN updates β
- **Prune when α ≥ β**
- α, β are passed DOWN to the children; node values are passed UP
**Worked trace [N]:** A(MAX) → B, C (MIN) → D, E, F, G (MAX) → leaves D(2,3) E(5,9) F(0,1) G(7,5)
```
              A(MAX)=3
           /          \
       B(MIN)=3      C(MIN)=1
       /    \         /     \
    D=3    E=5      F=1     G ✂
   / \    / \      / \     / \
  2   3  5  9✂    0   1   7   5
```
1. A(α=-∞, β=+∞) → passed to B → passed to D
2. D (MAX): max(2,3)=3 → D=3
3. B (MIN): β=min(+∞,3)=3
4. E gets α=-∞, β=3; leaf 5 → α=5; **α(5) ≥ β(3) → prune 9**; E=5
5. B=min(3,5)=3 → A: α=max(-∞,3)=3
6. C gets α=3, β=+∞ → F: max(0,1)=1 → C: β=1
7. **α(3) ≥ β(1) → prune the whole G subtree**
8. A=max(3,1)=**3** · pruned: leaf 9 + subtree G
**Advantages [N]:** fewer nodes are explored; can search **about twice as deep** as minimax in the same time; best case (perfect ordering) **O(b^(d/2))**; pruning doesn't change the result. Used in chess, Go, tic-tac-toe.
**⚠️ Notes errors:** the deck says "O(b^(d/2)) = O(b^d)", but it should be O(b^(d/2)) = O(√(b^d)) · the deck says "traverse right to left", but the standard is **left to right** · the symbols are garbled in the deck ("if ≤ … Search" means **prune**)

### M9-b AO* (AND-OR graph search) (syllabus line; untested in PYQs → one-pager only) · Conf 1
**Analogy:** a wedding needs (venue **AND** catering) **OR** a destination-wedding package. AND = every sub-task must be done; OR = any one option is enough.
**Problem reduction [N]:** break a complex problem into smaller sub-problems, solve each; the problem is solved when all the needed sub-problems are solved.
**Def [N]:** AO* is the AND-OR graph search algorithm, an extension of A*, for problems with multiple sub-goals (**AND** nodes) or alternative sub-goals (**OR** nodes). Works on a DAG.
**Cost rule [B]:** OR node → cost = **min** over the children of (edge cost + h(child)) · AND arc → cost = **sum** over all its children of (edge cost + h(child))
**Steps [N]:** 1. Start at the initial node and expand it. 2. Pick the most promising (lowest-cost) path using h. 3. Expand its unexpanded node, compute the costs of its children. 4. **Backtrack and revise** the costs of the ancestors with the new costs (the best path can switch!). 5. Mark a node **SOLVED** when its goal/terminal children are solved (AND: all of them, OR: any one). 6. Repeat until the start node is SOLVED.
**Worked example [B]** (every edge cost = 1; h: B=3, C=2, D=3, E=6, F=8, G=0 goal, H=0 goal)
```
              A
          /      \___AND___
         B        C       D
        / \       |       |
       E   F      G       H
```
1. Expand A: via B (OR) = 1+3 = **4** · via C–D (AND) = (1+2)+(1+3) = 7 → choose B, A=4
2. Expand B: min(1+6, 1+8) = 7 → B revised 3→7 → backtrack: A via B = 1+7 = 8 > 7 → **switch to the C–D AND arc**, A=7
3. Expand C: 1+0 = 1, SOLVED · Expand D: 1+0 = 1, SOLVED → A = (1+1)+(1+1) = **4**, all children solved → **A SOLVED**
Solution graph: A → {C→G, D→H}, cost 4
| | A* | AO* |
|---|---|---|
| Graph | OR graph | AND-OR graph |
| Solution | a path | a solution graph/tree |
| AND sub-goals | can't handle | handles them |
| Optimal | yes (admissible h) | not guaranteed: stops once it finds a solution [GFG] |
**⚠️ Notes errors:** the deck calls f(n) the "actual cost", but it's the *estimated* total cost · the deck's worked example is pasted ChatGPT text with an inconsistent diagram → use the example above

### M2 ES core: def, characteristics, architecture, problem types, justification, knowledge sources (2025 Q1c, Q3a, Q3b, Q8a) · Conf 1
**Analogy:** an ES = a doctor in a box. Knowledge base = the doctor's memory/books · inference engine = the doctor's brain that reasons · working memory = this patient's symptoms on today's slip · explanation module = the doctor telling you "why I'm asking this, how I concluded it"
**Def [N]:** Expert systems are knowledge-based programs that provide expert-quality solutions to problems in a specific domain. Core components = knowledge base + inference engine. Knowledge is extracted from the human expert by a knowledge engineer.
**Characteristics [N+B]:** 1. Domain-specific (narrow area) [N] 2. Expert-level performance [B] 3. Knowledge-based, uses heuristics/thumb rules rather than certainties [N] 4. Explanation facility (how/why) [N] 5. Handles uncertain/incomplete knowledge [N] 6. Knowledge is separate from the inference engine, so it's easy to modify [B] 7. Adequate response time + reliability [B]
**Architecture diagram (draw this):**
```
 Human Expert --> Knowledge Acquisition & Learning Module --> KNOWLEDGE BASE
                          ^                                  - static (rules, facts)
                     Case History                            - dynamic (working memory)
                          ^                                        ^
                          +------- INFERENCE ENGINE <--------------+
                                   (inference + control: fwd / bwd chaining)
                                     ^                    ^
                       Explanation Module (How/Why)   Special Interfaces (uncertainty)
                                     ^
                 User <-------> USER INTERFACE
```
**Components [N]:**
- **Knowledge base:** static KB = rules + facts, compiled in, don't change · dynamic KB = **working memory**: facts of the current consultation; empty at the start, grows, deleted at the end
- **Inference engine:** inference mechanism + control strategy; searches the KB to derive new knowledge using matching/unification and modus ponens; control strategy = the order in which rules fire -> **forward chaining** (data-driven: facts -> conclusion) / **backward chaining** (goal-driven: goal -> check the facts; Prolog uses it)
- **Knowledge acquisition module:** adds/deletes/updates knowledge
- **Case history:** stores past consultations -> learning, case-based reasoning
- **Explanation module:** **How** = how the solution was reached · **Why** = why a question is asked. E.g. measles: "Since you have fever, cough, running nose and rule R says..., measles is concluded"
- **User interface:** interactive dialogue (Q&A) with the user
- **Special interfaces:** handle uncertainty (confidence factors)
**KR & organization (Q3a 2nd half) [N+B]:** knowledge is represented as rules/frames/semantic nets (-> M5) and organized as the static KB (permanent domain knowledge) + dynamic working memory (case data); rules are grouped by sub-task; the inference engine is kept separate from the KB
**Types of problems [B, Waterman]:** Interpretation (data -> meaning, DENDRAL) · Prediction (weather, PROSPECTOR) · **Diagnosis** (MYCIN: blood infections) · **Design/configuration** (XCON/R1: VAX computers) · Planning · Monitoring · Debugging · Repair · Instruction · Control
**Justification (Q8a) [B]:** experts are scarce/expensive · expertise is preserved when experts retire · consistent decisions · available 24x7 · works in hazardous places · faster decisions · trains novices · reduces cost
**Structure (Q8a)** = the architecture above · **Knowledge sources [N]:** textbooks, reports, case studies, empirical data, the domain expert's experience

### M5 KR techniques: rules, frames, semantic nets, decision trees (2025 Q6a, Q1f; pre-univ Q6a, Q1b) · Conf 1
**Analogy:** the same fact "Jerry is a brown cat owned by Priya" stored 4 ways: an IF-THEN rule (traffic rules) · a form with blanks (frame = an Aadhaar form) · a mind-map (semantic net) · a flowchart of yes/no questions (decision tree)
**1. Production rules [N]:** (condition, action) pairs, "IF condition THEN action". Parts: set of rules + working memory + recognize-act cycle. Several rules matching at once = conflict set → choosing one = conflict resolution.
Example: IF (at bus stop AND bus arrives) THEN get into the bus · IF (on bus AND unpaid) THEN pay charges
+ natural language, modular (easy to add/remove a rule) · − no learning, inefficient when many rules are active
**2. Semantic network [N]:** knowledge as a graph: **nodes = objects, arcs = relationships**. Relations: IS-A (inheritance), kind-of.
```
 Animal
   ^ is-a
 Mammal
   ^ is-a
 Cat <--is-a-- Jerry --owned-by--> Priya
                 |
                 +--colour--> Brown
```
+ natural, transparent, easy to understand/extend · − slow (traverses the whole net), no quantifiers (for all/some), no standard link names
**3. Frames [N]:** a record-like structure: a collection of **slots + values (fillers)** describing an entity; **facets** = constraints/aspects of a slot (e.g. IF-NEEDED); derived from semantic nets → the ancestor of classes/objects; supports default values + inheritance.
Example (Book): Title = Artificial Intelligence · Genre = CS · Author = Peter Norvig · Edition = 3rd · Year = 1996 · Pages = 1152 [N]
+ groups related data, easy to add slots, defaults, easy to visualise · − the inference mechanism is hard to process
**4. Decision trees [B]** (not in the notes): internal node = a test/question on an attribute, branch = an answer, leaf = a decision/conclusion. Each root→leaf path = one IF-THEN rule.
```
        Fever?
       /     \
     Yes      No
     /          \
  Cough?      Healthy
  /    \
Yes     No
 |       |
Flu    Viral fever
```
+ easy to understand, converts directly into rules, fast · − becomes huge for big problems, hard to update, weak with uncertainty
**Comparison table (for the 7M answer):**
| | Rules | Semantic net | Frames | Decision tree |
|---|---|---|---|---|
| Form | IF-THEN | graph (nodes + arcs) | slots + fillers | tree of questions |
| Best for | procedural "what to do" knowledge | relationships, inheritance | describing objects with attributes | classification/diagnosis |
| Plus | modular | visual | defaults, grouping | easy to follow |
| Minus | inefficient with many rules | slow, no quantifiers | hard inference | grows huge |
(The 4th technique in the notes = logical representation (propositional/predicate logic), mention it only in the 2-mark "name the techniques" answer)

### M3 ESDLC = stages of development = building process (2025 Q1d, Q4a 10M, Q7a; Unit II + III) · Conf 1
**Analogy:** building a house: choose the plot (problem selection) → make a sample room / model house (prototype) → full architect blueprint (formalization) → build the whole house (implementation) → inspection + fixes (evaluation) → maintenance forever
**Diagram (draw this):**
```
 Problem Selection --> Prototype Construction --> Formalization --> Implementation --> Evaluation
        ^                                                                                 |
        +------------------------- feedback / revise (iterative) ---------------------------+
```
**Phases (syllabus = Waterman version) [B, phase names from the syllabus]:** running example = a medical-diagnosis ES
1. **Problem selection:** pick a problem that suits an ES: a real expert exists, narrow domain, the task needs expert knowledge (not common sense), takes an expert minutes to hours, high payoff; identify the domain expert + knowledge engineer, define the goal/scope. *Eg: diagnose blood infections; an infectious-disease doctor is available.*
2. **Prototype construction:** quickly build a small demo version (a few dozen rules) with a shell to test feasibility, get the expert's feedback, and choose the KR + tool. *Eg: 50 rules for 3 infections.*
3. **Formalization:** plan the full system: define the concepts and relations, KR scheme (rules/frames), control strategy (forward/backward chaining), user interface, detailed design. *Eg: decide on IF-THEN rules + backward chaining, list every symptom.*
4. **Implementation:** the KE codes all the knowledge into the tool, expands the KB, and connects the UI and explanation module, giving the full working system. *Eg: 500 rules, how/why explanations.*
5. **Evaluation:** test on real cases, compare with the expert's answers, check accuracy, speed and usability; fix errors → loop back. *Eg: run on 100 past patient cases and compare with the doctor.* (After this comes long-term evolution/maintenance.)
**Notes version [N] (write it as "another view"):** Identification (KE + expert find the problem features, scope, resources, goal) → Conceptualization (decide the concepts, relations, control mechanism) → Formalization (express them in the tool's framework: data structures, inference rules, control strategies) → Implementation (convert into a working program = prototype) → Testing (the expert evaluates the prototype, feedback → revise)
**Mapping:** identification ≈ problem selection · conceptualization + formalization ≈ formalization · testing ≈ evaluation
**Features:** phases are interdependent and overlapping; iterative (keep revising); KE + domain expert work together in every phase [N]

### M4 Knowledge Acquisition mega: KA, knowledge engineer, KE vs domain expert, cognitive behaviour, techniques, knowledge engineering, expert KA (2025 Q1e, Q4b, Q5a, Q7b, Q8b; Units II + III + IV) · Conf 1
_Notes are thin here: only the KE line + "KA is difficult" are [N]; the rest is [B] from Waterman / Durkin (the syllabus textbook)._
**Analogy:** KE = a journalist interviewing a famous chef (domain expert) to write the recipe book (knowledge base). The chef cooks by instinct ("thoda sa namak"); the journalist has to turn that into exact steps.
**KA def [B]:** the process of extracting, structuring and organizing knowledge from domain experts (and books, reports, cases) and transferring it into the knowledge base. It's the **bottleneck** of ES development, slow and hard [N: "difficult to obtain and encode knowledge"].
**Knowledge engineering [N]:** the process of gathering knowledge from the domain expert and codifying it according to a formalism (rules/frames) = the whole job of building an ES.
**Knowledge engineer [N+B]:** the person who extracts knowledge from the human expert and builds the ES [N]. **Responsibilities [B]:** 1. elicit knowledge from the expert (interviews etc.) 2. choose the KR scheme + tool/shell 3. encode the knowledge into the KB 4. build and refine the prototype 5. test/validate with the expert 6. maintain/update the KB
**Domain expert vs KE [B]:**
| | Domain expert | Knowledge engineer |
|---|---|---|
| Who | specialist in the field (doctor) | AI/ES specialist |
| Gives | domain knowledge, heuristics, cases | structure, KR, coding |
| Role in KA | answers, solves sample problems, evaluates the prototype | asks, observes, records, formalizes |
**Cognitive behaviour and its effect on KA [B]** (how experts think → why KA is hard):
- **Tacit / compiled knowledge:** experts do things automatically and can't explain how ("I just know")
- Experts give **general rules but act on exceptions**, so what they say ≠ what they do
- Memory limits + **bias** (recent/dramatic cases), inconsistency, fatigue in long sessions
- **Communication gap:** jargon; the KE doesn't know the domain
- Expert's fear of being replaced / reluctance, limited time
**How the KE handles it (the "influence" part of Q4b) [B]:** builds rapport + trust · uses think-aloud/observation to capture tacit knowledge · asks about concrete cases, not general "how do you…" questions · avoids leading questions · short sessions · cross-checks with several experts / cases · learns the basic domain vocabulary first
**KA techniques [B]:**
1. **Interviews:** unstructured (open talk, early stage) / structured (fixed, planned questions)
2. **Protocol analysis (think-aloud):** the expert solves a real problem while speaking his thoughts aloud; recorded + analysed
3. **Observation:** the KE watches the expert at real work
4. **Case analysis:** the expert explains past solved cases
5. **Repertory grid:** a grid of elements (e.g. diseases) × constructs (e.g. symptoms) rated by the expert (Kelly's personal construct theory)
6. **Card / concept sorting:** the expert groups concept cards → reveals the hierarchy
7. **Questionnaires**
8. **Machine learning / induction:** rules learnt automatically from examples (e.g. ID3 decision trees) = automated KA
**Compare 3 (Q5a 7M):**
| Technique | Advantages | Limitations |
|---|---|---|
| Interview | simple, flexible, good for the overview | time-consuming, misses tacit knowledge, depends on the KE's skill |
| Protocol analysis | captures real reasoning + tacit knowledge | speaking aloud disturbs the expert, a huge transcript to analyse |
| Observation | the real behaviour, not what they say | slow, the expert may act differently when watched, no "why" |
| Machine learning | fast, no expert time, finds hidden patterns | needs lots of good data, rules may be hard to understand |
**Expert knowledge acquisition (Unit IV Q8b) [B]:** = KA from human experts; methods: **manual** (interviews, observation by the KE), **semi-automatic** (KA tools/editors the expert uses directly, e.g. TEIRESIAS for MYCIN), **automatic** (machine learning/induction)
**Process (diagram):** Domain expert ⇄ (dialogue) ⇄ Knowledge engineer → formalize → Knowledge base ← test/refine ← (back to the expert)

### M6 Tools: languages, shells, system-building aids, support facilities, tool selection (2025 Q6b, Q8b; Units I + III + IV) · Conf 1
_Notes have almost nothing here (only the Prolog lines are [N]); the rest is [B] from Waterman's "A Guide to Expert Systems" (the syllabus textbook), Ch. on ES tools._
**Analogy:** building a website: write everything in raw code (language: LISP/Prolog) · use a ready template where you only fill in content (shell: EMYCIN) · helpers that check your content (building aids + support facilities)
**ES tools: 4 categories [B, Waterman]:**
```
                      ES Building Tools
   +--------------------+-----------+-------------+--------------------+
 Programming        Knowledge Eng.   System-Building    Support
 Languages          Languages        Aids               Facilities
 - problem-oriented - skeletal       - KA aids          - debugging aids
   (C, FORTRAN)       (shells:         (TEIRESIAS,      - I/O facilities
 - symbol manip.      EMYCIN)          ROGET, ID3)      - explanation
   (LISP, PROLOG)   - general        - design aids      - KB editor
                      (OPS5, CLIPS)    (AGE)
```
**AI programming / ES languages (Unit I + IV):**
- **LISP** [B]: LISt Processing, McCarthy 1958; symbolic processing, everything is a list, recursion, functions as data; used in MYCIN
- **Prolog** [N+B]: PROgramming in LOGic; knowledge = facts + rules, query-driven; **built-in backward chaining, unification + backtracking** [N]; "most suitable for implementing rule-based systems" [N]. Eg: `parent(ram, shyam).  grandparent(X,Z) :- parent(X,Y), parent(Y,Z).`
- **Features of ES languages (Q8b) [B]:** symbol manipulation · list processing · pattern matching · built-in inference (unification, backtracking) · recursion · dynamic memory · interactive development
**Shell [B]:** an ES with its knowledge base removed = inference engine + UI + explanation facility + KB editor ready-made; the developer only adds the domain knowledge. **EMYCIN = "Empty MYCIN"**. Others: CLIPS (NASA, C), JESS (Java), EXSYS, KEE, ART
+ fast development, no heavy programming, built-in explanation · − fixed KR + inference, less flexible, may not fit the problem
**System-building aids [B]:** programs that help acquire + represent knowledge and design the ES:
- **KA aids:** TEIRESIAS (helped experts add/debug MYCIN rules), ROGET, SEEK; induction tools (ID3) that learn rules from examples
- **Design aids:** AGE (helps design the system's architecture)
**Support facilities [B]:** built into tools to make development easier:
- **Debugging aids:** tracing (which rule fired), breakpoints
- **I/O facilities:** menus, graphics, natural-language interface
- **Explanation facility:** how/why for the developer + user
- **Knowledge base editor:** add/modify rules, syntax checking, consistency checking
**How they assist the stages (Q6b 2nd half) [B]:** KA aids → problem selection/formalization (getting knowledge in) · design aids → formalization · KB editor → implementation · debugging + tracing → evaluation/testing · explanation → evaluation + user trust · I/O → delivering to the user
**Tool selection (Unit III) [B]:** first understand the problem, then pick the tool. Match: 1. KR needed (rules/frames) 2. inference/control (forward/backward) 3. uncertainty handling 4. explanation + UI needs 5. KB size + speed 6. hardware/platform + cost 7. vendor support + documentation 8. developer skill. Rule: choose the **simplest tool that fits** (a shell if the problem matches a shell; a language if it's unusual).

### M8-lite Applications quick-sheet (2025 Q9a + Q9b = the whole Q9, pre-univ Q9 same, Q1g) · Conf 1
_Not in the notes at all → all [B]. Template for each: what it is (1 line) → how AI/ES helps (2 lines) → example/benefit._
**Universal opener (write it first in Q9):** in manufacturing, ES capture the knowledge of experienced engineers/planners as rules, so decisions become fast, consistent and available 24x7; AI adds learning (NN), vision and optimisation.
| Area | What it is | How AI/ES helps |
|---|---|---|
| **CAD** (Computer-Aided Design) | designing parts on a computer | knowledge-based design: rules suggest designs + check design standards/manufacturability; automates repetitive design; generative design/optimisation |
| **CAPP** (Computer-Aided Process Planning) | deciding the sequence of operations, machines, tools to make a part | **Variant** CAPP: fetch the plan of a similar part (GT family) and edit · **Generative** CAPP: the ES creates a new plan from rules (machine, tool, sequence, cutting parameters). Links CAD → CAM |
| **Process selection** | choosing the best process (casting/forging/machining…) | the ES asks for material, shape, tolerance, quantity, cost → rules rank the feasible processes |
| **GT** (Group Technology) | grouping similar parts into part families → cellular manufacturing | AI (pattern recognition/clustering/NN) classifies parts automatically (coding like Opitz) and forms machine cells; helps variant CAPP |
| **MRP II** (Manufacturing Resource Planning) | planning materials, capacity, schedule, finance | AI forecasts demand, optimises schedules, handles uncertainty, what-if analysis |
| **Adaptive control** | a machine adjusts its own parameters in real time | sensor feedback (tool wear, vibration, temperature) → ES/fuzzy/NN rules change feed/speed → optimal, safe machining |
| **Robotics** | robots for welding, assembly, pick-and-place | vision (perception), path planning (search like A*), task planning, learning; the ES decides actions by rules |
| **Process control** | monitoring/controlling continuous processes (chemical, steel) | the ES watches sensor data, detects deviations, advises/takes corrective action in real time (operator advisor) |
| **Fault diagnosis** | finding the cause of a machine fault from symptoms | the classic ES "diagnosis" task: symptom → fault rules, backward chaining, explains why; less downtime |
| **Failure analysis** | finding the root cause after a failure + preventing a repeat | the ES uses the case history of past failures + FMEA knowledge → root cause + preventive actions |
**Closing line:** benefits = less downtime, consistent quality, lower cost, the experts' knowledge is preserved.

## ⚠️ Mistakes / weak spots (re-check before the exam)
- (9 Dec) Missed the BFS-vs-DFS choice when the goal is shallow → goal near the root = **BFS**
- (12 Dec) A* 2-marker: **write the formula f(n)=g(n)+h(n) and define g and h**, don't just describe it in words
- (12 Dec) "Admissible": always add the definition **h(n) ≤ h\*(n) (never overestimates)**
- (12 Dec) It's "Uniform **Cost** Search", not "control"; in a trace answer, write the **final path + its cost**
- (12 Dec) α-β 2-marker: α = best (highest) value for MAX so far, **initial -∞**; β = best (lowest) for MIN, **initial +∞**; **prune when α ≥ β**. Always write all three
- (12 Dec) Alpha-beta best case = **O(b^(d/2))**, searches ~2× deeper than minimax
- (12 Dec) 7M trace: write the **step-by-step α/β values**; a bare final answer gets ~3/7. Write "**subtree G pruned**", not "C pruned" (C was evaluated, value 2)
- (13 Dec) ES characteristics ≠ advantages. Write **domain-specific, expert-level performance, explanation facility (how/why), uses heuristics**, not "no emotion / cost-effective"
- (13 Dec) Chaining: use the keywords **forward = data-driven, backward = goal-driven** + 1 example
- (13 Dec) Architecture 7M: the diagram alone isn't enough → **one line per box** (KB static/dynamic, IE + chaining, explanation how/why, UI, KA module)
- (13 Dec) Semantic net: an arc belongs to the node it's true for. "Owned by Rahul", "black", "4 legs" come out of **Tommy**, not Dog. Arrows go upward: Tommy --is-a--> Dog --is-a--> Mammal
- (13 Dec) Frame: frame name = Tommy, slot **is-a: Dog** (not "dog mammal: true"); make a separate Dog frame with is-a: Mammal
- (13 Dec) Plateau wording: "current state" / "the algorithm", not "pointer"
- (14 Dec) "Compare 3 techniques" = draw a **table with Advantages | Limitations columns**; give the interview a clear plus (simple, flexible, good overview)
- (14 Dec) Spellings: KR = Knowledge **Representation** (not "reservation"); **Repertory** grid (not "respiratory")
