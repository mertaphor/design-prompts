<img src="assets/header.webp" width="100%" alt="20 design prompts, with examples. Free, from Mert Aslan (@mertdotdesign)." />

# 20 design prompts

The prompts I use on real product work, written so the answer is specific enough to act on: ranked, exact, in px, hex or words. Each one has when to use it, the prompt, a filled-in example and why it works.

They work in Claude, ChatGPT, Gemini and Figma Make. Replace everything in `[brackets]`. Attach a screenshot when a prompt talks about "this screen".

**[Critique](#critique) · [States and edge cases](#states-and-edge-cases) · [Systems](#systems) · [Copy](#copy) · [Research](#research) · [Handoff](#handoff)**

## Critique

### 01 · The senior critique

**Use it when** a screen feels off and you can't say why.

```text
Act as a senior product designer. Critique [this screen] for hierarchy, spacing, contrast and copy. List the 5 problems that hurt usability most, ranked by impact. For each: what's wrong, why it matters, and the exact fix in px, hex or words.
```

**Example:** `[this screen]` → a screenshot of your pricing page at 1440 px.
**Why it works:** ranking and exact values stop vague "make it pop" feedback.

### 02 · The five-second test

**Use it when** you need to know if a page explains itself.

```text
You're seeing [this page] for the first time, for five seconds. Say what you think it is, who it's for and what you'd click first. Then list what made you unsure, and rewrite the headline and the main button so none of that is left.
```

**Example:** `[this page]` → the hero of a landing page, cropped at the fold.
**Why it works:** it answers the three questions a visitor asks before they scroll.

### 03 · The accessibility pass

**Use it when** you want to catch the failures before an audit does.

```text
Review [this screen] against WCAG 2.2 AA: text contrast, target size, focus order, labels, error identification and motion. List every failure with the success criterion number, where it is and the fix.
```

**Example:** `[this screen]` → a checkout form, with its error state.
**Why it works:** criterion numbers make the list checkable, not a matter of taste.

### 04 · The hierarchy squint

**Use it when** everything on a screen shouts at once.

```text
Describe what someone sees first, second and third on [this screen]. The goal of the screen is [goal]. If the order doesn't serve the goal, change size, weight, colour or position until it does, and say what to change by how much.
```

**Example:** `[goal]` → "start a free trial".
**Why it works:** it judges the layout by the job it has to do.

## States and edge cases

### 05 · Every state, not just the happy one

**Use it when** you design anything that loads, fails or can be empty.

```text
List every state of a [file upload] component: empty, hover, dragging, uploading, success, partial failure, error, offline and disabled. For each, write the UI copy in under 8 words and say what the user can do next.
```

**Example:** `[file upload]` → a comment box, a search field, a data table.
**Why it works:** AI is great at exhaustive lists. You're great at choosing.

### 06 · The edge-case hunter

**Use it when** you're about to hand off to developers.

```text
Here is my [checkout] flow: [steps]. Find the edge cases I haven't designed: long names, missing data, slow network, expired sessions, permissions, huge numbers. Group them by screen and mark the ones that would block launch.
```

**Example:** `[steps]` → cart, address, delivery, payment, confirmation.
**Why it works:** developers find these in week three. Find them on day one.

### 07 · Empty states that help

**Use it when** a screen has nothing in it yet.

```text
Write the empty states for [screen]: first use, no results, everything cleared, and failed to load. For each: a headline under 6 words, one line of help, and one primary action.
```

**Example:** `[screen]` → the projects list of a team tool.
**Why it works:** an empty screen is the first lesson in how the product works.

### 08 · The form stress test

**Use it when** a form has to survive real people.

```text
Here is my [sign-up] form: [fields]. List what people will type that breaks it: formats, lengths, pasted text, autofill, names with accents or one word, international addresses and phone numbers. For each, give the validation rule and the error message.
```

**Example:** `[fields]` → full name, email, phone, company, password.
**Why it works:** it designs the rules and the copy together, before launch.

## Systems

### 09 · Type scale on demand

**Use it when** you start a product, or clean one up.

```text
Build a type scale for a [data-heavy SaaS dashboard]. Base 16px, ratio 1.2. Give size, line-height, weight and letter-spacing for display, h1–h4, body, small and label. Output CSS custom properties and say where each is used.
```

**Example:** `[data-heavy SaaS dashboard]` → a reading app, a marketing site.
**Why it works:** constraints in, a system out. It pastes straight into code.

### 10 · The spacing scale

**Use it when** spacing is decided screen by screen.

```text
Create a spacing scale for [product] on a 4px base. Name each token, give its value and say where it's used: inside components, between components, between sections. Output CSS custom properties.
```

**Example:** `[product]` → a mobile banking app.
**Why it works:** named tokens end the "is it 18 or 20?" debate.

### 11 · Colours by role

**Use it when** a palette exists but nobody knows which colour goes where.

```text
Turn this palette into semantic colour roles: [hex values]. Roles: background, surface, text, muted text, border, primary, success, warning, danger. Check every text-on-background pair for WCAG AA contrast and adjust the ones that fail.
```

**Example:** `[hex values]` → #2448FF, #1C1950, #F4F2FF, #FFD23F.
**Why it works:** roles survive a rebrand; raw hex values don't.

### 12 · The component spec

**Use it when** a component needs to be built the same way twice.

```text
Write a spec for a [button] component: variants, sizes, states, anatomy, spacing, tokens, keyboard and screen-reader behaviour, and do/don't rules. Make it a set of tables a developer can build from.
```

**Example:** `[button]` → a select menu, a toast, a date picker.
**Why it works:** the questions a developer would ask are answered up front.

## Copy

### 13 · Microcopy that sounds human

**Use it when** your error messages read like a server log.

```text
Rewrite these UI messages so they're specific, calm and blame-free. Under 10 words each, keep the action the user should take, and give 2 options per message: [paste messages]
```

**Example:** `[paste messages]` → "Error 403", "Invalid input", "Something went wrong".
**Why it works:** error messages are UX. Most of them read like a stack trace.

### 14 · Buttons that say what happens

**Use it when** your buttons say "Submit", "OK" or "Continue".

```text
These buttons are vague: [labels, with the screen each is on]. Rewrite each as a verb and an object that says what happens next, in 3 words or fewer where you can.
```

**Example:** "Submit" on a booking form → "Book the table".
**Why it works:** people read the button, not the paragraph above it.

### 15 · Onboarding, halved

**Use it when** onboarding copy is longer than the product.

```text
Here's my onboarding copy: [paste]. Cut it by half without losing anything a new user needs to take their first action. Show it before and after, with word counts.
```

**Example:** `[paste]` → the welcome tour of an analytics tool.
**Why it works:** the word counts keep the cut honest.

## Research

### 16 · The interview script

**Use it when** you're about to talk to users.

```text
Write a 30-minute interview script to learn why [people] [behaviour]. Open questions only, none leading, ordered from context to behaviour to pain points, each with two follow-up probes.
```

**Example:** `[people] [behaviour]` → "freelancers stop using their invoicing app".
**Why it works:** no leading questions means you hear their story, not yours.

### 17 · The review miner

**Use it when** you have reviews but no time to read them all.

```text
Here are [number] app store reviews: [paste]. Group them into themes, count each theme, quote one review per theme, and rank the themes by how often they stop someone from [getting value].
```

**Example:** `[getting value]` → "booking their first appointment".
**Why it works:** counts and quotes turn opinions into a priority list.

### 18 · The competitor teardown

**Use it when** you need patterns, not screenshots.

```text
Compare the [sign-up] flows of [A], [B] and [C], step by step: how many steps and fields, what each asks for first, and how each shows its value before asking. End with 3 patterns worth borrowing and 1 to avoid.
```

**Example:** `[sign-up]` → onboarding, checkout, cancellation.
**Why it works:** it ends in decisions, not a gallery.

## Handoff

### 19 · Handoff notes

**Use it when** the design leaves your hands.

```text
Write developer handoff notes for [this screen]: layout rules, responsive behaviour at [breakpoints], interactions and animations with durations, every state, and anything easy to miss. Plain bullets, grouped by component.
```

**Example:** `[breakpoints]` → 375, 768 and 1440 px.
**Why it works:** "anything easy to miss" is where the bugs live.

### 20 · The QA checklist

**Use it when** the build is ready for review.

```text
Turn this design into a QA checklist for the built version: [screens or description]. Cover visuals, states, responsive behaviour, accessibility and copy. Every item answerable with yes or no.
```

**Example:** `[screens or description]` → the five screens of a settings flow.
**Why it works:** yes-or-no items get checked; vague ones get skipped.

---

Made by **Mert Aslan**, product designer and full-stack developer. One design tip a day on Instagram at [@mertdotdesign](https://www.instagram.com/mertdotdesign/), and the work at [mert.design](https://mert.design).

Free to use and share, under [CC BY 4.0](LICENSE.md). A star helps other designers find it.
