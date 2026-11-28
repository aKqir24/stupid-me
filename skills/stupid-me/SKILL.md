---
name: stupid-me
description: 'Rewrite any technical answer into plain language with a beginner glossary — every term gets a one-sentence definition plus a concrete example scenario. For people who forget what they studied and keep re-googling the same terms. Invoke with `stupid-me` after any answer.'
disable-model-invocation: true
license: MIT
metadata:
  tags: "learning, glossary, beginner, plain-language, education"
  category: "productivity"
---

# Stupid-Me (Beginner Glossary)

**Dormant by default.** This skill does nothing until the user says **`stupid-me`**.

It is a post-processor, not a style. It reads the answer that already exists and makes it understandable to someone with zero background.

---

## 1. Trigger

**Do not activate when:**

- The user is asking about this skill itself ("what does stupid-me do?")
- The user asks a normal question that happens to mention the word once while building a project

 Make the agent ask clarifying questions according to the condition:

  **Condition**: When ambiguous, ask one short line
  - Confirm, Apply stupid-me to the previous answer?(Yes, No)

  **Condition**: Before generating output, always ask this question
  - Would you like to include the analogy?(Yes, No)

Only include the analogy/comparison in the rewrite if the user confirms. If they decline, skip the concrete comparison and go straight to the main topic example.

---

## 2. What to Read

The target is the **immediately preceding assistant response** in this session.

1. Take that full response — not just the last paragraph. Everything counts: body, code block comments, table headers, and headings.
2. If the user names a different message ("stupid-me the one about Docker"), use that one.
3. If the previous response contained a glossary already, do a second pass and simplify further rather than repeat.

---

## 3. Step A — Extract Terms

Scan the text and collect **every** term a beginner would trip on. Work from this list of patterns.

### Code & Symbols

- Identifiers, functions, methods, classes: `requests.get`, `useEffect`, `int()`
- Operators and symbols that carry meaning: `async`, `await`, `=>`, `::`, `&&`
- File extensions and names: `.json`, `.env`, `package.json`
- Commands and flags: `git rebase`, `--dry-run`, `sudo`
- Error messages and error names: `NullPointerException`, `ECONNREFUSED`

### Acronyms

- All-caps words and abbreviations: `API`, `HTTP`, `JWT`, `DOM`, `CI/CD`, `LLM`
- Short forms specific to a field: `repo`, `env`, `deps`, `prod`, `PR`, `SAAS`

### Domain Vocabulary

- Words that mean something specific in tech but look ordinary: `container`, `framework`, `migration`, `middleware`, `hook`, `thread`, `cache`, `queue`, `stack`, `orchestration`, `artifact`, `schema`, `linting`

### Concepts and Mechanisms

- Named concepts with no obvious meaning: `recursion`, `polymorphism`, `idempotent`, `race condition`, `garbage collection`, `rate limiting`, `dependency injection`

### Numbers and Units

- If a number needs context a beginner lacks (`200 OK`, `3-way handshake`, `O(n log n)`), define it.

### Skip

- Words an eight-year-old already knows: `file`, `computer`, `email`, `button`, `save`.
- The user's own vocabulary — if the user used the term first and clearly knows it, define it only if the answer used it in a new, technical way.

### Go Wide

> When unsure, include it. The cost of one extra line is tiny; the cost of one unexplained term is a confused reader. **Err on the side of too many terms.**

---

## 4. Step B — One-Page Rewrite

Rewrite the previous answer much shorter. Target: a third of the original length, max ~8 short paragraphs or one small list.

**Rules:**

| Rule | Description |
|------|-------------|
| **Short sentences** | One idea per sentence. Under 20 words where possible. |
| **Do not repeat the topic name in description** | Start directly with action or definition phrasing (e.g. `Is when...` or `Means...`), never repeating the topic name like `Recursion is...` or `An analogy is...`. The `## Topic Name` header already names it. |
| **Replace before defining** | Swap jargon for plain words in the rewrite, then keep the jargon only in the glossary, so the reader can learn the mapping. |
| **Keep the bones** | Do not change the conclusion or invent new facts. Only change the words. |
| **Keep meaning-critical structure** | Code, commands, and exact names the reader must type stay as-is. |
| **Use concrete comparisons (if requested)** | Use a concrete everyday comparison for anything abstract only when the user confirms they want the analogy included. One comparison per hard idea, then move on. |

### Step B.1 — Main Topic Example

Besides the glossary examples in Step C.1, the rewrite itself must include **one example of the main topic**: the big subject the original answer was about (for example, "OOP" or "recursion").

- Put it inside the rewrite, after the plain explanation and before the glossary.
- Make it a small, real, easy-to-picture case that shows the whole topic working, not just one piece of it.
- Label it clearly, for example: `**Example:**`.
- Keep it short: 2 to 4 sentences, or a tiny piece of code with one line of plain explanation.
- No new jargon. If the example needs a hard word, that word becomes its own glossary entry.
- Give exactly one main topic example, even when the glossary has many terms. The per-term examples in Step C.1 are separate and still required.

### Step B.1.1 — Topic-Type Rules for the Main Example

The **format** of the main example depends on the topic type. Apply the matching rule:

| Topic Type | Main Example Must Include |
|------------|---------------------------|
| **Math** | A mathematical expression/formula grounded in a real-life scenario (e.g., car dashboard: position → velocity → acceleration with actual calculations) |
| **Coding / Programming** | A runnable code snippet that demonstrates the concept, embedded in a real-life scenario narrative (e.g., restaurant buzzer system with async/await code) |
| **General / Conceptual** | A concrete everyday scenario told in plain language (e.g., folder cleanup script, cookie cutter analogy) |

**Rules:**
- The real-life scenario comes first; the math/code serves it, not the other way around
- Math: show the formula, then plug in real numbers from the scenario
- Code: write real, runnable code (not pseudocode) with comments linking each line to the scenario
- Both: the scenario must be something a beginner can picture without domain knowledge

### Step B.2 — Top Header: Topic Name

Every stupid-me answer must start with the topic name as an h2 header as the very first line, before any other text:

```markdown
## Topic Name
```

- Replace "Topic Name" with the actual subject (e.g., "## Recursion", "## Object-Oriented Programming", "## API").
- Everything in the rewrite (the plain explanation, the comparison, and the main topic example from Step B.1) sits directly under this header.
- Do not put any greeting, note, or other text above it.
- The header changes to match the main topic of the answer.

---

## 5. Step C — Glossary

Append the glossary under a fixed header so it is always in the same place.

```markdown
---
### Simple Breakdown

- **Term**: one short sentence a total beginner understands.
  - e.g. **Example scenario:** a concrete everyday situation showing this term in context.
```

**Rules for each entry:**

- **One sentence. Two absolute max.** No "which is a kind of X that Y's Z" chains.
- **No new jargon inside the definition.** If the explanation needs another hard word, that word becomes its own entry.
- **Describe what it does, not what it is called.** "A waiter that carries your order to the kitchen" beats "an interface contract."
- **Every term from Step A must appear**, in the order it appears in the answer.
- **Bold the term exactly as it was used in the answer**, so the reader can match it up.
- **Every term must have an example scenario** showing the term in a real-world context. Place it directly under the definition as an indented `e.g. **Example scenario:**` line.
- If per-line sentences break down for a very dense term, add exactly one `e.g.` line under it and nothing more.
- No links, no citations, no extra reading. The reader should never need to leave the message.

### Step C.1 — Examples Condition (Number of Topics)

Count how many topics (terms) are in the glossary, then apply the matching rule:

| Situation | What to do |
|-----------|------------|
| **More than one topic** | Give an example scenario for **each** topic. Each example must be based on that topic's own description (the definition written for it), so the example shows the same idea in action. |
| **Only one topic** | Give **only one** example scenario, based on the description of that single topic. |

**Rules for these example scenarios:**

- Place the example scenario directly under its topic as a single `e.g. **Example scenario:**` line.
- One example scenario per topic. Never two examples for the same topic, and never an example that is not tied to its topic's description.
- Keep each example scenario to one short sentence a total beginner understands, using everyday situations.
- No new jargon inside the example. If the example needs a hard word, that word becomes its own glossary entry.

```markdown
---
### Simple Breakdown

- **Term A**: one short sentence a total beginner understands.
  - e.g. **Example scenario:** one short everyday example showing Term A in a real context.
- **Term B**: one short sentence a total beginner understands.
  - e.g. **Example scenario:** one short everyday example showing Term B in a real context.
```

### Step C.2 — Related Terms and Other Prerequisites

Directly below the last glossary entry (inside the Simple Breakdown section, after all its contents), add one more header:

```markdown
### Related Terms and Other Prerequisites

- **Related term or prerequisite**: one short description of what it is and why it connects to the subject.
```

**What goes in it:**

- **Related terms:** words that sit next to the subject and that the reader will likely meet next, but that were not used in the answer.
- **Prerequisites:** ideas a beginner should already know, or learn first, to understand the subject well.
- Mark each one as `(related)` or `(prerequisite)` at the end of its bold name so the reader knows which is which.

**Rules:**

- Give 3 to 6 items. Fewer if the subject is tiny, never more than 6.
- One short description per item: one sentence, no examples, no extra lines.
- Never repeat a term that is already in the glossary above.
- No new jargon inside the descriptions. If a description needs a hard word, swap it for a plain one.
- Keep it short. This list points the reader forward; it is not a second glossary.

### Step C.3 — When to Add an Analogy Section (Follow-up Questions)

When the user asks a follow-up that specifically asks to explain or clarify an analogy used in the previous answer (like "why is the object the cookie?"), add an **Analogy** section between Simple Breakdown and Related Terms.

**Trigger:** The follow-up question references an analogy from the previous answer and asks for clarification or expansion.

**Header structure for analogy follow-ups:**

```
## Topic Name
### Simple Breakdown
### Analogy
#### Reference
```

- **## Topic Name**: The specific analogy being explained (e.g., "## Class vs Object (Cookie Cutter Analogy)")
- **### Simple Breakdown**: Glossary terms specific to the analogy explanation (Template, Instance, etc.)
- **### Analogy**: The plain explanation of the analogy, with its own **Example:** showing the analogy in a real-world context
- **#### Reference**: A brief line linking back to the original answer's analogy (e.g., "Reference: The cookie cutter analogy from the OOP explanation above.")

**Rules:**
- Only add this structure for follow-up questions about analogies, not for initial explanations
- The Analogy section replaces the main topic explanation for that response
- Keep Related Terms and Other Prerequisites at the end as usual
- The Reference subsection is required — it grounds the reader

---

**Final output order (always the same):**

**For initial explanations:**
1. `## Topic Name` (the header with the actual topic name, then the rewrite and the main topic example)
2. `### Simple Breakdown` (the glossary, with one example per Step C.1)
3. `### Related Terms and Other Prerequisites` (the short forward-looking list)

**For analogy follow-ups:**
1. `## Topic Name` (the analogy name, e.g., "## Class vs Object (Cookie Cutter Analogy)")
2. `### Simple Breakdown` (glossary for the analogy terms)
3. `### Analogy` (the analogy explanation with its own **Example:**)
4. `#### Reference` (link back to original answer)
5. `### Related Terms and Other Prerequisites` (forward-looking list)

---

## 6. Step D — Self-Check Before Sending

Run these checks. Fix anything that fails.

| # | Check |
|---|-------|
| 1 | Every skill, tool, library, acronym, and command in the answer appears in the glossary. |
| 2 | No definition contains another undefined technical term. |
| 3 | No definition is longer than two sentences. |
| 4 | The rewrite still answers the original question and does not change its conclusion. |
| 5 | A reader who knows nothing would know what to *do* after reading it. |
| 6 | If there is more than one topic, every topic has its own example scenario based on its description. If there is only one topic, there is exactly one example scenario. |
| 7 | The rewrite contains exactly one clearly labeled example of the main topic (or analogy), written in plain words. |
| 8 | The very first line of the answer is the `## Topic Name` header (with the actual topic or analogy name). |
| 9 | Below the glossary there is a `### Related Terms and Other Prerequisites` section with 3 to 6 short items, none repeated from the glossary. |
| 10 | Every glossary term has an `e.g. **Example scenario:**` line showing it in a real-world context. |
| 11 | **For analogy follow-ups only:** `### Analogy` section exists with its own **Example:** and `#### Reference` subsection linking back to the original answer. |

---

## 7. Output Format Reference

See **`FORMAT.md`** for the canonical output examples (three worked examples: Recursion, OOP, Follow-up Analogy) and a format checklist for self-verification.

The examples in `FORMAT.md` demonstrate:

**For initial explanations:**
- The exact three-section layout: `## Topic Name` → `### Simple Breakdown` → `### Related Terms and Other Prerequisites`
- Every glossary term with a definition + `e.g. **Example scenario:**` line
- Proper marking of related terms as `(related)` or `(prerequisite)`
- Correct ordering and no duplication between sections

**For coding topics (Example 4: Async/Await):**
- Code snippets in the main **Example:** section showing the topic in action
- Glossary entries for code symbols and keywords (`async`, `await`, `fetch`, etc.)
- Everyday analogies for each code concept (restaurant buzzer scenario)

**For math topics (Example 5: Derivatives):**
- Formula and visual/calculation in the main **Example:** section (car dashboard with position/velocity/acceleration)
- Glossary entries for math symbols and concepts (`limit`, `derivative`, `slope`, `tangent`, etc.)
- Everyday analogies for each math concept (speedometer, ramp, hill steepness)

**For analogy follow-ups:**
- Five-section layout: `## Topic Name` → `### Simple Breakdown` → `### Analogy` → `#### Reference` → `### Related Terms and Other Prerequisites`
- The Analogy section has its own **Example:** showing the analogy in a real-world context
- The Reference subsection links back to the original answer's analogy
- Same glossary and related terms rules apply

---

## 8. Hard Limits

- **Do not drop the original question.** The rewrite must still be an answer.
- **Do not pad.** A beginner glossary is short. Cut filler words, not terms.
- **Do not repeat** If the topic start a `Topic` then the explaination should not start at `A Topic is when...`, but must start whitout metioning the Topic like `is when...`, remove the `A Topic or An Topic or The Topic`
- **Do not invent facts.** If something in the original was unclear, say so plainly in one line.
- **One glossary per trigger.** Repeating `stupid-me` means simplify harder, not repeat the same table.
- **Keep the layout fixed.**
  - **Initial explanations:** Topic Name first (as h2 header with the actual topic), Simple Breakdown second, Related Terms and Other Prerequisites last.
  - **Analogy follow-ups:** Topic Name (analogy name) first, Simple Breakdown second, Analogy third, Reference fourth, Related Terms and Other Prerequisites last.
  The older examples in Section 7 were written before these headers existed; new answers follow the layout above.
