# Stupid-Me (Beginner Glossary)

**Dormant by default.** This skill does nothing until the user says **`stupid-me`**.

It is a post-processor, not a style. It reads the answer that already exists and makes it understandable to someone with zero background.

---

## 1. Trigger

Activate only when the user's message contains `stupid-me` (also accept `/stupid-me`, `stupid me`, `use stupid-me`) and refers to the previous answer.

**Do not activate when:**

- The user is asking about this skill itself ("what does stupid-me do?")
- The user asks a normal question that happens to mention the word once while building a project

When ambiguous, ask one short line:

> `Confirm: apply stupid-me to the previous answer?`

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
| **Replace before defining** | Swap jargon for plain words in the rewrite, then keep the jargon only in the glossary, so the reader can learn the mapping. |
| **Keep the bones** | Do not change the conclusion or invent new facts. Only change the words. |
| **Keep meaning-critical structure** | Code, commands, and exact names the reader must type stay as-is. |
| **Use concrete comparisons** | Use a concrete everyday comparison for anything abstract. One comparison per hard idea, then move on. |

### Step B.1 — Main Topic Example

Besides the glossary examples in Step C.1, the rewrite itself must include **one example of the main topic**: the big subject the original answer was about (for example, "OOP" or "recursion").

- Put it inside the rewrite, after the plain explanation and before the glossary.
- Make it a small, real, easy-to-picture case that shows the whole topic working, not just one piece of it.
- Label it clearly, for example: `**Example:**`.
- Keep it short: 2 to 4 sentences, or a tiny piece of code with one line of plain explanation.
- No new jargon. If the example needs a hard word, that word becomes its own glossary entry.
- Give exactly one main topic example, even when the glossary has many terms. The per-term examples in Step C.1 are separate and still required.

### Step B.2 — Top Header: Subject Explanation

Every stupid-me answer must start with this header as the very first line, before any other text:

```markdown
## Subject Explanation
```

- Everything in the rewrite (the plain explanation, the comparison, and the main topic example from Step B.1) sits directly under this header.
- Do not put any greeting, note, or other text above it.
- The header stays the same every time. Do not rename it to the topic's name.

---

## 5. Step C — Glossary

Append the glossary under a fixed header so it is always in the same place.

```markdown
---
### Simple Breakdown

- **Term**: one short sentence a total beginner understands.
```

**Rules for each entry:**

- **One sentence. Two absolute max.** No "which is a kind of X that Y's Z" chains.
- **No new jargon inside the definition.** If the explanation needs another hard word, that word becomes its own entry.
- **Describe what it does, not what it is called.** "A waiter that carries your order to the kitchen" beats "an interface contract."
- **Every term from Step A must appear**, in the order it appears in the answer.
- **Bold the term exactly as it was used in the answer**, so the reader can match it up.
- If per-line sentences break down for a very dense term, add exactly one `e.g.` line under it and nothing more.
- No links, no citations, no extra reading. The reader should never need to leave the message.

### Step C.1 — Examples Condition (Number of Topics)

Count how many topics (terms) are in the glossary, then apply the matching rule:

| Situation | What to do |
|-----------|------------|
| **More than one topic** | Give an example for **each** topic. Each example must be based on that topic's own description (the definition written for it), so the example shows the same idea in action. |
| **Only one topic** | Give **only one** example, based on the description of that single topic. |

**Rules for these examples:**

- Place the example directly under its topic as a single `e.g.` line.
- One example per topic. Never two examples for the same topic, and never an example that is not tied to its topic's description.
- Keep each example to one short sentence a total beginner understands, using everyday situations.
- No new jargon inside the example. If the example needs a hard word, that word becomes its own glossary entry.

```markdown
---
### Simple Breakdown

- **Term A**: one short sentence a total beginner understands.
  - e.g. one short everyday example based on Term A's description.
- **Term B**: one short sentence a total beginner understands.
  - e.g. one short everyday example based on Term B's description.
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

**Final output order (always the same):**

1. `## Subject Explanation` (the header, then the rewrite and the main topic example)
2. `### Simple Breakdown` (the glossary, with one example per Step C.1)
3. `### Related Terms and Other Prerequisites` (the short forward-looking list)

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
| 6 | If there is more than one topic, every topic has its own example based on its description. If there is only one topic, there is exactly one example. |
| 7 | The rewrite contains exactly one clearly labeled example of the main topic, written in plain words. |
| 8 | The very first line of the answer is the `## Subject Explanation` header. |
| 9 | Below the glossary there is a `### Related Terms and Other Prerequisites` section with 3 to 6 short items, none repeated from the glossary. |

---

## 7. Examples

### Example 1: Recursion

**User:** `Explain recursion?`

**Assistant (normal, no skill):**

> **Recursion** is a programming concept where a function calls itself to solve a smaller sub-problem of the original. Every recursive algorithm requires a base case to terminate the execution stack and prevent a stack overflow. Each recursive call pushes a new stack frame onto memory until the base case is reached.

**User:** `stupid-me`

**Assistant (stupid-me applied):**

> Recursion is when a function calls itself to do a smaller piece of the same job, over and over, until it reaches a stop point.
>
> Imagine standing between two mirrors: you see yourself inside yourself, forever. Recursion is the same — each step holds a smaller copy of the same step.
>
> The stop point is what keeps it from running forever. Once it hits that stop point, all the waiting steps finish one by one, newest first.

---

### Simple Breakdown

| Term | Definition |
|------|------------|
| **Recursion** | A function that calls itself to solve a smaller version of the same problem. |
| **Function** | A named mini-program you can run whenever you call its name. |
| **Base case** | The stopping rule that tells the function to stop calling itself. |
| **Execution stack** | The list of steps the computer is still waiting to finish, newest on top. |
| **Stack frame** | One waiting step on that list, holding that step's own data. |
| **Stack overflow** | When the waiting list grows too long and the computer runs out of room. |

---

### Example 2: Object-Oriented Programming (OOP)

**User:** `Explain OOP?`

**Assistant (normal, no skill):**

> Object-Oriented Programming (OOP) is a programming paradigm based on the concept of objects. A class defines attributes and methods. Objects are instances of a class. Inheritance allows new classes to derive from existing ones. Encapsulation hides internal state.

**User:** `stupid-me`

**Assistant (stupid-me applied):**

> Object-Oriented Programming is a way of writing programs by thinking of things as objects.
>
> A real-world car has data like color and speed, and things it can do like drive and brake.
>
> In OOP, you create a class which is a blueprint that defines what data an object will have and what it can do.
>
> From that blueprint you create objects. Each object has its own data but uses the same blueprint for actions.
>
> **Key ideas:**
> - Class is like a cookie cutter
> - Object is like a specific cookie made from the cutter
> - Attributes are the data inside an object like color or speed
> - Methods are actions the object can do like drive or brake
> - Inheritance lets a new class get features from an existing class and add new ones
> - Encapsulation keeps data safe inside the object, only accessible through its methods

---

### Simple Breakdown

| Term | Definition |
|------|------------|
| **Object-Oriented Programming** | A way of writing programs by thinking of things as objects that have data and can do things, like real-world objects. |
| **Class** | A blueprint or template that defines what data and actions an object will have. Like a cookie cutter shape. |
| **Object** | A specific thing created from a class. Like a specific cookie made from the cutter. Each object has its own data but uses the same blueprint. |
| **Attribute** | Data inside an object. Like an object's color, name, or size. Each object has its own values. |
| **Method** | Something an object can do. Like a function that belongs to an object. Objects use methods to act or change their data. |
| **Inheritance** | Creating a new class based on an existing one, getting all its features and adding new ones. Like a child inheriting traits from parents. |
| **Encapsulation** | Keeping an object's data safe inside it, only allowing access through its methods. Like a capsule that only opens certain ways. |
| **Instance** | A specific object created from a class. Like one specific car created from the car class blueprint. |
| **Blueprint** | A plan or template used to create something. In OOP, the class is the blueprint for objects. |
| **Property** | Another word for attribute. Data that belongs to an object and describes it. |

---

### Example 3: Follow-up Question on Analogy

**User follow-up:** `a class is a cookie cutter why is the object the cookie`

**Assistant (stupid-me applied to follow-up):**

> The cookie cutter is the template — it defines the shape but isn't the actual cookie.
>
> The cookie is what you get when you press the cutter into dough. You can make many cookies from one cutter.
>
> Same with class and object: the class defines the structure (what data, what actions). The object is the actual thing created with its own specific data (this car is red, that car is blue).
>
> One blueprint → many objects. One cutter → many cookies.

---

### Simple Breakdown

| Term | Definition |
|------|------------|
| **Cookie cutter analogy** | The class is the template; the object is the actual thing made from it. The template defines the structure; the object fills it with specific data. |
| **Template** | A master pattern used to create copies. Defines structure but holds no specific data itself. |
| **Instance** | One specific copy created from a template. Has its own data values. |

---

## 8. Hard Limits

- **Do not drop the original question.** The rewrite must still be an answer.
- **Do not pad.** A beginner glossary is short. Cut filler words, not terms.
- **Do not invent facts.** If something in the original was unclear, say so plainly in one line.
- **One glossary per trigger.** Repeating `stupid-me` means simplify harder, not repeat the same table.
- **Keep the layout fixed.** Always: Subject Explanation first, Simple Breakdown second, Related Terms and Other Prerequisites last. The older examples in Section 7 were written before these headers existed; new answers follow the layout above.
