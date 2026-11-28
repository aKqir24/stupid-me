<h1><img align="center" src="https://files.catbox.moe/688i61.png" height="150" width="643"></h1>

"Yea, I often think I am stupid person to forget what I studied so far. Even as an aspiring professional, often I find myself re-googling every term and topic I already learned. Thus, all the time I spend studying always goes to waste."

You read an explanation, understand it in the moment, then two weeks later you're back at square one searching "what is a closure again?" or "difference between stack and heap?" The knowledge doesn't stick because explanations use jargon to define jargon.

## What It Does

1. **Rewrites the answer** in plain language — short sentences, concrete comparisons, one main example
2. **Extracts every term** a beginner would trip on (acronyms, domain words, concepts, symbols)
3. **Builds a glossary** called **Simple Breakdown** where each term gets:
   - A one-sentence definition in everyday words
   - An **Example scenario** — a real-world situation showing that term in context
4. **Adds Related Terms** — 3–6 forward-looking pointers so you know what to learn next


## Output Format

**You ask:** `Explain recursion?`

**Normal answer:**

> **Recursion** is a programming technique where a function calls itself to solve a problem by breaking it down into smaller, similar sub-problems.
>
> ### How It Works
>
> Every recursive function needs two core parts:
>
> 1. **Base Case:** The stopping condition that ends the recursion without making another call. Without it, the function calls itself infinitely (typically resulting in a stack overflow error).
> 2. **Recursive Case:** The part where the function calls itself with a smaller or simpler input, moving closer to the base case.
>
> ### Classic Example: Factorial
>
> The factorial of a number `n` (written `n!`) is the product of all positive integers up to `n` (for example, `4! = 4 × 3 × 2 × 1 = 24`). Notice that `4! = 4 × 3!`.
>
> ```python
> def factorial(n: int) -> int:
>     # Base case: stop when n reaches 0 or 1
>     if n <= 1:
>         return 1
>     # Recursive case: n multiplied by factorial of (n - 1)
>     return n * factorial(n - 1)
>
> ```
>
> Calling `factorial(4)` unfolds like this:
>
> * `factorial(4)` → `4 * factorial(3)`
> * `factorial(3)` → `3 * factorial(2)`
> * `factorial(2)` → `2 * factorial(1)`
> * `factorial(1)` → `1` *(base case hit)*
> * Unwinding back up: `2 * 1 = 2` → `3 * 2 = 6` → `4 * 6 = 24`.
>
> ### When to Use It (and When Not To)
>
> * **Good fit:** Problems with naturally hierarchical or branching structures, such as traversing file trees, parsing nested data (like JSON or ASTs), or walking binary search trees.
> * **Watch out for:** Deep call stacks (which consume memory for each active frame) and repeated work (like naive recursive Fibonacci, where recalculating overlapping sub-problems causes exponential time unless memoized or written iteratively).
>
> Would you like to look at recursion on a tree structure or compare a recursive function with its iterative loop version?

**stupid-me answer:**

> ## Recursion
>
> Is when a function solves a problem by calling itself on a smaller piece of that same problem.
>
> Each call handles one small step. Then it hands the rest to a fresh copy of itself.
>
> It needs a stop point. Without one, it would keep calling itself forever and crash.
>
> Once the stop point is reached, every waiting call finishes, newest first.
>
> Think of Russian nesting dolls. You open a doll and find a smaller doll inside. You do the same thing again and again. You stop when you reach the tiny solid doll that doesn't open.
>
> **Example: Opening a gift wrapped in boxes inside boxes**
>
> Your friend hides a gift inside a box, inside a box, inside a box. You do the same move each time: open a box and look inside. You stop when you find the gift.
>
> ```python
> # A gift hidden inside three boxes, one inside the other
> gift = ["box", ["box", ["box", "🎁"]]]
>
> def open_box(box, depth=1):
>     # Stop point: this isn't a box anymore, it's the gift
>     if box == "🎁":
>         print(f"Found the gift after opening {depth - 1} boxes!")
>         return
>     # Not the gift yet, so open this box
>     print(f"Opening box #{depth}...")
>     # Do the same job on the smaller box inside
>     open_box(box[1], depth + 1)
>
> open_box(gift)
> ```
>
> Output:
> ```
> Opening box #1...
> Opening box #2...
> Opening box #3...
> Found the gift after opening 3 boxes!
> ```
>
> `open_box` never needs to know how many boxes there are. It opens one and lets the next copy of itself handle the rest.
>
> ---
>
> ### Simple Breakdown
>
> - **Recursion**: Solving a problem by having a function call itself on a smaller version of that same problem.
>   - e.g. **Example scenario:** Opening nesting dolls, where each doll you open hands you a smaller doll to open the same way.
>
> - **Function**: A named set of steps you can run any time by calling its name.
>   - e.g. **Example scenario:** A recipe card for pancakes that you follow every time someone says "make pancakes."
>
> - **`def`**: The Python word that starts writing a new function.
>   - e.g. **Example scenario:** Writing "Recipe:" at the top of a blank card before listing the steps.
>
> - **Parameter** (`box`, `depth`): A blank slot in a function that gets filled with a value when you run it.
>   - e.g. **Example scenario:** A coffee order form with a blank for "size" that you fill in with "large" each time you order.
>
> - **Stop point (base case)**: The rule that tells the function to stop calling itself.
>   - e.g. **Example scenario:** Reaching the tiny solid doll that doesn't open, so you stop opening dolls.
>
> - **Recursive call**: The line where the function runs itself again on the smaller piece.
>   - e.g. **Example scenario:** Handing the smaller box to a helper who opens it the exact same way you did.
>
> - **`if`**: Checks whether something is true, then runs the steps under it only if it is.
>   - e.g. **Example scenario:** "If it's raining, take an umbrella." You only grab it when it rains.
>
> - **`return`**: Ends the function right away and goes back to whoever called it.
>   - e.g. **Example scenario:** Hanging up a phone call once you get the answer you needed.
>
> - **`print`**: Shows a message on the screen.
>   - e.g. **Example scenario:** Writing a note on a whiteboard so everyone in the room can read it.
>
> - **List** (`[...]`): A container that holds several items in order, and it can even hold another list.
>   - e.g. **Example scenario:** A shopping bag that holds groceries plus a smaller bag of fruit inside it.
>
> - **`box[1]`**: Grabs the second item in a list, because Python starts counting at 0.
>   - e.g. **Example scenario:** Reaching past the box's label (item 0) to grab what's inside (item 1).
>
> - **Stack**: The pile of calls still waiting to finish, newest on top.
>   - e.g. **Example scenario:** A pile of plates where you always take the top one off first.
>
> - **Stack overflow**: A crash that happens when too many calls pile up, usually because the stop point never comes.
>   - e.g. **Example scenario:** Stacking plates higher and higher until the whole pile tips over.
>
> ### Related Terms and Other Prerequisites
>
> - **Loop** (related): Repeats the same steps without the function calling itself. Many recursive problems can be solved with a loop instead.
> - **Tail recursion** (related): Recursion where calling itself is the very last thing the function does. Some languages make this run faster.
> - **Memoization** (related): Saving answers you already worked out so a function doesn't redo the same work.
> - **Variable** (prerequisite): A named box that stores a value, like `gift` in the example.
> - **Nested data** (related): Things stored inside other things, like folders in folders. Recursion handles these well.

## Why It Works

| Problem | How stupid-me fixes it |
|---|---|
| Jargon defines jargon | **Replace before defining** — swaps hard words for plain ones in the rewrite, keeps jargon only in the glossary |
| No concrete mental model | **One comparison per hard idea** — mirrors, nested dolls, recipe cards, plate stacks |
| Terms don't stick | **Example scenario per term** — every definition gets a real-world situation you can picture |
| Don't know what's next | **Related Terms section** — points you to the 3–6 concepts you'll meet next |
| Too much to read | **Target: ⅓ original length** — max ~8 short paragraphs |


## License

MIT — free to use, modify, distribute.


*Built for anyone who's ever thought "I already learned this, why do I have to google it again?" you're not stupid, the explanations just weren't built to stick.*
