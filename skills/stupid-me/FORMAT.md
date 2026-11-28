# FORMAT.md — stupid-me Output Examples

This file contains the canonical output examples for the stupid-me skill. The skill (`SKILL.md`) references these examples by number.

---

## Topic-Type Rules for Main Examples

**Every stupid-me output must include one main-topic example (labeled `**Example:**`) in the rewrite section. The format of this example depends on the topic type:**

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

---

## Example 1: Recursion

### User Question
```
Explain recursion?
```

### Normal Answer (without skill)
> **Recursion** is a programming concept where a function calls itself to solve a smaller sub-problem of the original. Every recursive algorithm requires a base case to terminate the execution stack and prevent a stack overflow. Each recursive call pushes a new stack frame onto memory until the base case is reached.

### User Trigger
```
stupid-me
```

### stupid-me Output

## Recursion

Recursion is when a function calls itself to do a smaller piece of the same job, over and over, until it reaches a stop point.

Imagine standing between two mirrors: you see yourself inside yourself, forever. Recursion is the same — each step holds a smaller copy of the same step.

The stop point is what keeps it from running forever. Once it hits that stop point, all the waiting steps finish one by one, newest first.

**Example:** A folder cleanup script: you tell it to clean the Downloads folder. It checks each item — if it's a folder, it calls itself to clean that subfolder first. It keeps going deeper until it finds a folder with no subfolders (the stop point), then works its way back up, deleting empty folders as it returns.

---

### Simple Breakdown

- **Recursion**: A function that calls itself to solve a smaller version of the same problem.
  - e.g. **Example scenario:** Like a cleaning crew that cleans a building floor by floor — each floor has rooms, and to clean a room they might need to clean the closet inside it first, which means cleaning the shelf inside the closet, until they reach a shelf with nothing inside (the stop point).

- **Function**: A named mini-program you can run whenever you call its name.
  - e.g. **Example scenario:** Like a recipe card — you follow the steps whenever you want to make that dish.

- **Base case**: The stopping rule that tells the function to stop calling itself.
  - e.g. **Example scenario:** Like a "stop" sign in the nested folders — the folder with no subfolders tells the script to stop going deeper.

- **Execution stack**: The list of steps the computer is still waiting to finish, newest on top.
  - e.g. **Example scenario:** Like a stack of plates — the last plate placed is the first one you take off.

- **Stack frame**: One waiting step on that list, holding that step's own data.
  - e.g. **Example scenario:** Like one plate in the stack, holding that specific meal's ingredients.

- **Stack overflow**: When the waiting list grows too long and the computer runs out of room.
  - e.g. **Example scenario:** Like stacking plates until the stack falls over — too many waiting steps crash the program.

### Related Terms and Other Prerequisites

- **Iteration** (related): Solving a problem by repeating a loop instead of calling yourself.
- **Tail recursion** (related): A special recursion where the last thing the function does is call itself — some languages optimize this.
- **Memoization** (related): Remembering results of expensive calls so you don't recompute them.
- **Call stack** (prerequisite): The mechanism that tracks active function calls in any program, not just recursive ones.

---

## Example 2: Object-Oriented Programming (OOP)

### User Question
```
Explain OOP?
```

### Normal Answer (without skill)
> Object-Oriented Programming (OOP) is a programming paradigm based on the concept of objects. A class defines attributes and methods. Objects are instances of a class. Inheritance allows new classes to derive from existing ones. Encapsulation hides internal state.

### User Trigger
```
stupid-me
```

### stupid-me Output

## Object-Oriented Programming (OOP)

Object-Oriented Programming is a way of writing programs by thinking of things as objects.

A real-world car has data like color and speed, and things it can do like drive and brake.

In OOP, you create a class which is a blueprint that defines what data an object will have and what it can do.

From that blueprint you create objects. Each object has its own data but uses the same blueprint for actions.

**Key ideas:**
- Class is like a cookie cutter
- Object is like a specific cookie made from the cutter
- Attributes are the data inside an object like color or speed
- Methods are actions the object can do like drive or brake
- Inheritance lets a new class get features from an existing class and add new ones
- Encapsulation keeps data safe inside the object, only accessible through its methods

**Example:** A game character system: you create a `Character` class with health, speed, and an `attack()` method. From this, you create `Warrior` and `Mage` classes that inherit from `Character` — Warrior adds a `shield` attribute, Mage adds `mana`. Each player gets their own object instance: player1 is a Warrior with 100 health, player2 is a Mage with 50 mana. They share the same attack logic but have their own data.

---

### Simple Breakdown

- **Object-Oriented Programming**: A way of writing programs by thinking of things as objects that have data and can do things, like real-world objects.
  - e.g. **Example scenario:** Like a smartphone contacts app — each contact is an object with its own name, phone number, and photo, and you can call or message them (methods).

- **Class**: A blueprint or template that defines what data and actions an object will have. Like a cookie cutter shape.
  - e.g. **Example scenario:** Like a contact template in your phone — it defines fields for name, number, email, but isn't an actual contact until you fill it in.

- **Object**: A specific thing created from a class. Like a specific cookie made from the cutter. Each object has its own data but uses the same blueprint.
  - e.g. **Example scenario:** Like "Mom" in your contacts — a specific contact object with her name, her number, her photo, created from the contact template.

- **Attribute**: Data inside an object. Like an object's color, name, or size. Each object has its own values.
  - e.g. **Example scenario:** Like the phone number field in Mom's contact — it holds her specific number, different from Dad's contact which holds his number.

- **Method**: Something an object can do. Like a function that belongs to an object. Objects use methods to act or change their data.
  - e.g. **Example scenario:** Like tapping "Call" on Mom's contact — the contact object uses its call method to dial her number.

- **Inheritance**: Creating a new class based on an existing one, getting all its features and adding new ones. Like a child inheriting traits from parents.
  - e.g. **Example scenario:** Like a "Business Contact" template that has all regular contact fields plus company and job title — it inherits from the base contact template and adds new fields.

- **Encapsulation**: Keeping an object's data safe inside it, only allowing access through its methods. Like a capsule that only opens certain ways.
  - e.g. **Example scenario:** Like your phone's contact list — you can't directly edit the raw database; you must use the "Edit Contact" screen (method) to change a number.

- **Instance**: A specific object created from a class. Like one specific car created from the car class blueprint.
  - e.g. **Example scenario:** Like "Mom" and "Dad" — two separate contact instances created from the same contact template, each with their own data.

- **Blueprint**: A plan or template used to create something. In OOP, the class is the blueprint for objects.
  - e.g. **Example scenario:** Like the blank "Add Contact" form — it shows what fields exist but isn't a real contact until you save it.

- **Property**: Another word for attribute. Data that belongs to an object and describes it.
  - e.g. **Example scenario:** Like the "Favorite" star on Mom's contact — a property that marks this specific contact as a favorite.

#### Related Terms and Other Prerequisites
- **Polymorphism** (related): Using a single interface for different types of objects — like a "drive" method that works differently for cars, boats, and planes.
- **Interface** (related): A contract that defines what methods a class must have, without saying how.
- **Composition** (related): Building objects by combining other objects instead of inheriting — like a car *has an* engine, not *is an* engine.
- **Abstraction** (prerequisite): Hiding complex details and showing only what's necessary — the foundation of encapsulation.
- **Constructor** (related): A special method that runs when an object is created, setting up its initial data.

---

## Example 3: Follow-up Question on Analogy

### User Follow-up
```
a class is a cookie cutter why is the object the cookie
```

### stupid-me Output (applied to follow-up)

## Class vs Object (Cookie Cutter Analogy)

---

### Simple Breakdown

- **Cookie cutter analogy**: The class is the template; the object is the actual thing made from it. The template defines the structure; the object fills it with specific data.
  - e.g. **Example scenario:** Like a cookie cutter and cookies — the cutter defines the shape, each cookie is a real edible thing with its own frosting.

- **Template**: A master pattern used to create copies. Defines structure but holds no specific data itself.
  - e.g. **Example scenario:** Like a Word document template — it has the letterhead and placeholder fields but no actual client data until you create a document from it.

- **Instance**: One specific copy created from a template. Has its own data values.
  - e.g. **Example scenario:** Like the actual proposal.docx sent to Client A — it has Client A's name, date, and project details filled in.

### Analogy

The cookie cutter is the template — it defines the shape but isn't the actual cookie.

The cookie is what you get when you press the cutter into dough. You can make many cookies from one cutter.

Same with class and object: the class defines the structure (what data, what actions). The object is the actual thing created with its own specific data (this car is red, that car is blue).

One blueprint → many objects. One cutter → many cookies.

**Example:** A document template in Word: the template (.dotx) defines the layout, fonts, and placeholder fields. You don't send the template to clients — you create documents (.docx) from it. Each document is a separate instance with its own content (client name, date, details), but they all share the same structure from the template.

#### Reference

Reference: The cookie cutter analogy from the OOP explanation above.

---

### Related Terms and Other Prerequisites

- **Factory pattern** (related): A design pattern where a "factory" object creates other objects — like a bakery that uses many cutters to make many cookie types.
- **Prototype** (related): Creating new objects by copying an existing object instead of using a class — like cloning a cookie you already baked.
- **Serialization** (related): Saving an object's data so you can recreate it later — like writing down a cookie recipe from an existing cookie.

---

## Example 4: Async/Await (Coding Topic — Real-Life Scenario + Code)

### User Question
```
Explain async/await in JavaScript?
```

### Normal Answer (without skill)
> **Async/await** is syntactic sugar over Promises that makes asynchronous code look synchronous. An `async` function always returns a Promise. The `await` keyword pauses execution until the Promise resolves, allowing you to write sequential-looking code for non-blocking operations like `fetch`, database queries, or file I/O.

### User Trigger
```
stupid-me
```

### stupid-me Output

## Async/Await

Async/await is like ordering at a restaurant: you place an order (async), get a buzzer (Promise), wait for it to buzz (await), then pick up your food — while your friends keep talking the whole time.

You mark a function with `async` to say "this order takes time." Inside, `await` means "pause here until the buzzer sounds."

The rest of your program keeps running while this function waits.

**Example — Restaurant Order System:**
```javascript
// The menu: each dish is an async "order" that returns a Promise (buzzer)
async function orderBurger() {
  await waitForGrill(3000);        // await = wait for buzzer
  return "🍔 Burger ready";
}

async function orderFries() {
  await waitForFryer(2000);
  return "🍟 Fries ready";
}

async function orderDrink() {
  await waitForSoda(1000);
  return "🥤 Drink ready";
}

// Kitchen timers (simulated slow work)
function waitForGrill(ms)   { return new Promise(r => setTimeout(r, ms)); }
function waitForFryer(ms)  { return new Promise(r => setTimeout(r, ms)); }
function waitForSoda(ms)   { return new Promise(r => setTimeout(r, ms)); }

// Customer places order — gets buzzer (Promise), waits (await), gets food
async function serveCustomer() {
  const burger = await orderBurger();   // buzzer buzzes → burger in hand
  const fries  = await orderFries();    // next buzzer → fries in hand
  const drink  = await orderDrink();    // next buzzer → drink in hand
  return { burger, fries, drink };
}

// Other customers keep being served while this one waits
serveCustomer().then(meal => console.log("Served:", meal));
console.log("Next customer can order immediately!");
```
The `await` lines are where the customer waits at the counter. Other customers (code after `serveCustomer()`) don't wait — they order right away.

---

### Simple Breakdown

- **Async**: Marks a function as "this takes time" and gives you a buzzer (Promise).
  - e.g. **Example scenario:** Like a kitchen ticket printer — when you order a burger, the kitchen prints a ticket (async) and hands you a buzzer (Promise).

- **Await**: Means "stand here until your buzzer sounds, then take the food."
  - e.g. **Example scenario:** Like holding a buzzer at the pickup counter — you pause (await) until it vibrates, then grab your tray.

- **Promise**: The buzzer itself. It starts silent (pending), then either buzzes with food (resolves) or flashes "sold out" (rejects).
  - e.g. **Example scenario:** The physical buzzer on the table — you can't eat until it goes off.

- **setTimeout / Promise constructor**: The kitchen timer. It counts down in the background, then triggers the buzzer.
  - e.g. **Example scenario:** The grill timer — set for 3 minutes, rings when done, triggers your buzzer.

- **Non-blocking**: While you wait for your buzzer, other customers order and get their buzzers.
  - e.g. **Example scenario:** The cashier keeps taking orders — your wait doesn't stop the line.

- **Sequential await**: Waiting for burger, *then* fries, *then* drink — one buzzer at a time.
  - e.g. **Example scenario:** You pick up burger, then go back for fries buzzer, then drink buzzer — total time = sum of all.

### Related Terms and Other Prerequisites

- **Promise.all()** (related): Getting one mega-buzzer that buzzes only when *all* items are ready — parallel pickup.
- **Event loop** (prerequisite): The restaurant manager coordinating all buzzers, timers, and staff — the engine under the hood.
- **Try/catch** (related): A "complaint card" for when the kitchen flashes "sold out" (rejected Promise).
- **Callback** (related): The old way — giving the cashier your phone number so they call you (instead of a buzzer).
- **Top-level await** (related): Waiting at the counter before the restaurant even opens (module-level await).

---

## Example 5: Derivatives (Math Topic — Real-Life Scenario + Visual + Formula)

### User Question
```
Explain derivatives in calculus?
```

### Normal Answer (without skill)
> A **derivative** measures how a function changes as its input changes. It is the limit of the difference quotient: `f'(x) = lim(h→0) [f(x+h) - f(x)] / h`. Geometrically, it represents the slope of the tangent line to the curve at a point. Derivatives are used for optimization, rates of change, and physics (velocity = derivative of position).

### User Trigger
```
stupid-me
```

### stupid-me Output

## Derivatives

A derivative tells you **how fast something is changing right now** — like a speedometer for any curve.

Imagine driving: your position changes over time. The derivative of position is **velocity** (speed with direction). The derivative of velocity is **acceleration**.

**Formula:** `f'(x) = limit as h→0 of [f(x+h) - f(x)] / h`
This says: "Take a tiny step h, see how much the output changed, divide by the step size, then make the step infinitesimally small."

**Example — Car Dashboard:**
```
Position:  f(t) = t²        (t = time in seconds, distance in meters)
Velocity:  f'(t) = 2t       (derivative of position)
Acceleration: f''(t) = 2    (derivative of velocity)

At t = 3 seconds:
  Position = 9 meters
  Velocity = 6 m/s  (speedometer reads 6)
  Acceleration = 2 m/s² (speed increasing by 2 m/s every second)
```

Visual: Plot `t²` — it curves upward. At t=3, draw a line that just *kisses* the curve (tangent). Its slope = 6. That's the derivative.

---

### Simple Breakdown

- **Derivative**: The "right-now" rate of change — how fast the output moves per tiny input step.
  - e.g. **Example scenario:** Like a speedometer — it doesn't show average speed for the trip, it shows speed *this instant*.

- **Function (f(x))**: A rule that turns an input into an output. Like a machine: put in x, get out f(x).
  - e.g. **Example scenario:** A vending machine — press A1 (input), get Coke (output). The "rule" is the wiring inside.

- **Limit (h→0)**: Zooming in until the step is invisible. The slope of the secant line becomes the tangent line.
  - e.g. **Example scenario:** Like measuring a hill's steepness by standing on it vs. measuring from a mile away — up close, you feel the true grade.

- **Difference quotient**: `[f(x+h) - f(x)] / h` — average rate of change over a small step h.
  - e.g. **Example scenario:** Average speed on a road trip: (miles at end - miles at start) / hours driven. Derivative makes the trip infinitesimally short.

- **Tangent line**: The line that touches the curve at exactly one point and matches its direction there.
  - e.g. **Example scenario:** A straight ruler placed on a curved road — it only touches at one spot and shows which way the road goes *right there*.

- **Slope**: Rise over run — how much y changes per unit of x.
  - e.g. **Example scenario:** A ramp — 1 meter up for every 4 meters across = slope 0.25. Steeper ramp = bigger slope.

- **Second derivative (f'')**: The derivative of the derivative — rate of change of the rate of change.
  - e.g. **Example scenario:** Acceleration — how fast your *speed* is changing. Speedometer needle moving up = positive second derivative.

### Related Terms and Other Prerequisites

- **Integral** (related): The reverse — given speed at every moment, find total distance. Area under the curve.
- **Chain rule** (related): Derivative of a function inside a function — like "speed of the car inside the train."
- **Partial derivative** (related): Change when only *one* input varies (multivariable) — like "how does temperature change if I move north only?"
- **Critical point** (related): Where derivative = 0 — peaks, valleys, or flat spots. Used for optimization.
- **Continuity** (prerequisite): No jumps or gaps in the function — you can't have a derivative at a broken spot.
- **Limit** (prerequisite): The foundation — derivatives are *defined* as limits.

When producing output, verify against these examples:

| Check | Example 1 (Recursion) | Example 2 (OOP) | Example 3 (Analogy Follow-up) | Example 4 (Async/Await - Code) | Example 5 (Derivatives - Math) |
|---|---|---|---|---|---|
| Starts with `## Topic Name` (actual topic/analogy) | ✓ | ✓ | ✓ | ✓ | ✓ |
| Contains one main-topic example labeled `**Example:**` | ✓ | ✓ | ✓ (in Analogy section) | ✓ (with code snippet) | ✓ (with formula + visual) |
| `### Simple Breakdown` header present | ✓ | ✓ | ✓ | ✓ | ✓ |
| Every term has definition + `e.g. **Example scenario:**` line | ✓ (6 terms) | ✓ (10 terms) | ✓ (3 terms) | ✓ (6 terms) | ✓ (7 terms) |
| Definitions ≤ 2 sentences, no undefined jargon | ✓ | ✓ | ✓ | ✓ | ✓ |
| Example scenarios use everyday situations | ✓ | ✓ | ✓ | ✓ | ✓ |
| `### Related Terms and Other Prerequisites` present | ✓ (4 items) | ✓ (5 items) | ✓ (3 items) | ✓ (5 items) | ✓ (6 items) |
| Related items marked `(related)` or `(prerequisite)` | ✓ | ✓ | ✓ | ✓ | ✓ |
| No terms repeated between glossary and related | ✓ | ✓ | ✓ | ✓ | ✓ |
| **Initial: Layout order** Topic → Simple Breakdown → Related Terms | ✓ | ✓ | N/A | ✓ | ✓ |
| **Follow-up: Layout order** Topic → Simple Breakdown → Analogy → Reference → Related Terms | N/A | N/A | ✓ | N/A | N/A |
| **Follow-up: `### Analogy` section with `**Example:**`** | N/A | N/A | ✓ | N/A | N/A |
| **Follow-up: `#### Reference` subsection** | N/A | N/A | ✓ | N/A | N/A |
| **Code topics: Example includes runnable code snippet** | N/A | N/A | N/A | ✓ | N/A |
| **Code topics: Glossary covers code symbols (await, fetch, etc.)** | N/A | N/A | N/A | ✓ | N/A |
| **Math topics: Example includes formula + visual/calculation** | N/A | N/A | N/A | N/A | ✓ |
| **Math topics: Glossary covers math symbols (limit, derivative, slope)** | N/A | N/A | N/A | N/A | ✓ |