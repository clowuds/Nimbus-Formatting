# Nimbus Formatting Guide

**How roleplay presets are written in the Nimbus style — and how to write (or convert) your own in the same format.**

This guide is written for anyone who writes AI roleplay presets (SillyTavern, Tavo, or any prompt-based frontend). You do not need to know Nimbus to use it. Nimbus is the reference implementation: everything here is taken from the Original-format `Nimbus - Preset - v12.0.json`, and you can copy the patterns into your own preset whatever its content is.

---

## 1. Why formatting matters

A preset is just a list of named prompt blocks. Each block has a **name** (what you see in the UI), an **identifier**, an **enabled** flag, and **content** — the text the model actually reads. Only the content matters for formatting.

Most presets are written as long, friendly paragraphs. That works, but it has three costs:

- **Tokens.** Every word is paid for on every message. Prose rules are long and repeat themselves.
- **Ambiguity.** "Try not to overuse the word 'suddenly'" leaves the model to guess how hard "try" is.
- **Fragility.** When you edit later, prose rules are hard to keep consistent with each other.

The Nimbus style answers all three with a compressed, consistent grammar: tags, keys, lists, and two arrows. The model gets the same instruction in fewer tokens and with less room to misread it. This guide teaches that grammar as a general skill.

---

## 2. The building blocks at a glance

Every prompt's content takes one of a few shapes. Most prompts are wrapped in a **container tag** so the model can tell where the instruction starts and ends.

| Container | What it is for | Nimbus examples |
|---|---|---|
| `<directive>…</directive>` | Rules that shape *how the model writes* | Anti-Slopinator, Anti-Cliché, Prohibited Words, Anti-Robot, Act Not Tell |
| `<nimbus_utility>…</nimbus_utility>` | Functions that shape *what the model outputs* | Random Events, CYOA Choices, Trackers, Hidden Story Ledge, Voice Tones, Gradients, Glow, Kinetic Text, Story Props, Colored Speech |
| `<main_instructions>…</main_instructions>` | The core behaviour of the assistant | Core, GLM Models, jailbreak entries |
| `<planning_phase_instructions>…</planning_phase_instructions>` | Reasoning / chain-of-thought before the reply | Ultra-Light Plan, Assistant Plan, Narrator |
| `<tag>…</tag>` inside a `_base_OUTPUT` block | A literal template the model copies | every utility's output format |
| No container (or EJS only) | Mode switches and signposts | Auto/Story/Assistant Mode, READ ME notes |

Inside any prompt, the same six symbols do all the work:

| Symbol | Means | Example |
|---|---|---|
| `KEY = value` | a setting | `PRIORITY = MANDATORY` |
| `[a, b, c]` | a list | `REASON = [repetitive, cliché, robotic]` |
| `{a \| b}` or `[a\|b]` | a map, or "or" between items | `POSITION = [reasoning\|planning\|think\|cot\|thinking_block]` |
| `->` | "turns into" / what to do instead | `"he knocked twice" -> "the frame rattled"` |
| `=>` | a resolution: allowed or not | `... => ALLOWED` |
| `SCREAMING_SNAKE` | the prompt's own vocabulary | `describe_in_other_words` |

If you remember nothing else: **lists go in `[]`, maps go in `{}`, alternatives are joined with `|`, rules transform with `->`, and verdicts resolve with `=>`.**

> **Convention note.** `SCREAMING_SNAKE` (underscores between words, capitals) marks the prompt's internal vocabulary — it is not ordinary English and the model is not meant to repeat it. Ordinary prose appears only in quoted examples.

---

## 3. Directives — telling the model what to avoid

A directive is a rule block. Its shape is always: a short header, then one or more rules, each followed by worked examples.

### 3.1 The header

```text
<directive>
NAME = Anti-Slopinator
PRIORITY = MANDATORY
ENFORCEMENT = STRICT
REASON = [repetitive, cliché, robotic, unnatural, dramatic_sign-off]
```

- `NAME` — the directive's name (match your prompt name).
- `PRIORITY` — how much it matters: `MANDATORY`, `CRITICAL`, or `MEDIUM`.
- `ENFORCEMENT` — how hard: `STRICT`, optionally with a parenthetical like `STRICT (applies_in_every_case)`.
- `REASON` — a short list of *why* the rule exists. It costs almost nothing and keeps the block self-documenting.
- `SUBTITLE` — optional flavour line.

The header is the same for every directive. Change only the values.

### 3.2 `REPLACE = [...] -> ...` — the basic rule

The most common shape: a detection list on the left, the replacement behaviour on the right.

```text
REPLACE = [leverage, facilitate, utilize, ...] -> plain_conversational_wording
```

Read it as: "when the model is about to write one of these, do this instead." The left side is either `SCREAMING_SNAKE` tags or quoted literal phrases; the right side is one or more behaviours, comma separated.

A `REPLACE` line has four allowed shapes. Brackets mark a list of two or more items; a single item is never bracketed:

```text
REPLACE = item -> item
REPLACE = [item, item] -> item
REPLACE = item -> [item, item]
REPLACE = [item, item] -> [item, item]
```

`"phrase" | ANY_variation` is one item, so it is not bracketed unless it is one of two or more alternatives: `REPLACE = "deliberate" | ANY_variation -> ...`, but `REPLACE = ["jaw tighten" | "jaw clench" | ANY_variation] -> ...`. A single transform written inside brackets (`[a -> b]`) is written without them.

### 3.3 Grouped rules — adding *when* and *exceptions*

When a rule needs a trigger group, a condition, or a branch where it does *not* apply, wrap the whole thing in `{ }`:

```text
REPLACE = {Count_Words = [once, twice, ...] | Context = counting_used_as_rhythm_or_action_staging -> {describe_in_other_words = [what_action_changes, how_scene_reacts_to_it, what_character_gains_or_loses]} | real_quantities = [...] => ALLOWED}
```

Read it left to right:

1. `{Count_Words = [items]` — the detection list, named.
2. `| Context = <when it applies>` — optional.
3. `-> {describe_in_other_words = [details]}` — the replacement, written as a **nested map** listing the concrete things to say instead. Nested replacements in Nimbus are nearly always keyed `describe_in_other_words`.
4. `| exception = [...] => ALLOWED` — a branch where the rule is *allowed to not fire*.

Two important variants:

- **`| ANY_variation`** — "or any rephrasing of this tag". Put it on tag lists where you want the model to catch paraphrases. Exact single-word bans (`REPLACE = "deliberate" -> ...`) leave it off.
- **`=> ALLOWED` and `=> FAILURE`** — the verdict symbols. `=> ALLOWED` marks a case that is exempt; `=> FAILURE` marks a hard ban. A hard ban is better written as a `RULE` line (see 3.4) in newer presets; `ALLOWED` remains the natural way to attach an exception to a rule.

**Exceptions belong on the rule's own line**, as the `=> ALLOWED` branch. Do not write them as a separate `EXCEPTION = ...` line: the model reads the rule and the exception together in one breath, and the preset stays shorter.

### 3.4 `RULE` lines — behaviour conditions

`RULE` covers everything that isn't a token swap. The bracket follows the same logic as `REPLACE`: **`{ }` when there is a `=` or a `=>` at the top level of the line, `[ ]` otherwise.**

```text
RULE = [telling -> showing]                     plain transform
RULE = [[a|b]_c -> d]                           nested list in the text → still [ ]
RULE = [x -> [a|b] => c]                        nested => in the result → still [ ]
RULE = {a = [b, c]}                             named list (top-level =)
RULE = {a = [b, c] -> d}                        named list that transforms
RULE = {a => FAILURE}                           named verdict (top-level =>)
```

- `[a -> b]` — a plain "if this, then that" (or a plain list of things to do).
- `[a|b]` inside the line is just part of the text — it does not change the wrapper.
- `{a = [b, c]}` — a named statement: something is called `a`, and its value is the list.
- `{a = [b, c] -> d}` — the named statement also transforms.
- `{a => FAILURE}` — explicitly forbidden.

If a line does not fit, it is not a `RULE`: a bare transform belongs in `REPLACE = a -> b` (see 3.2), and any other named statement goes in `RULE = {Name = [...]}`.

Rule of thumb: **`REPLACE` is for concrete words and phrases; `RULE` is for behaviours.** Don't write a `RULE` that just repeats the `REPLACE` above it — the model has already been told.

### 3.5 Other header keys you will meet

Most directives only use the header + rules. A few add one-off settings. They follow the same shapes: a named statement is `RULE = {Key = [...]}`, a transform is `REPLACE = a -> b`, a list of switches is `RULE = {Key = [...]}`.

```text
RULE = {FILTER = [Apply_BEFORE = ANY_output]}          "run this before anything is written"
RULE = {WITH = [progress_story, continue_AFTER_input]}  ordering relative to the user's input
REPLACE = passive_silence -> show_what_character_does_instead_of_answering
RULE = {Syntax = [use_contractions, fragments_only_when_natural_not_for_drama]}
```

A bare `Key = value` line (like `Cold_Fix = {...}` or `Syntax = [...]`) is the old style — avoid it. Use them sparingly: a directive with five `REPLACE`s and no extra keys is the normal, healthy shape.

### 3.6 `EXAMPLES = [ ... ]` — the most important part

Every `REPLACE` should be followed by its own examples block:

```text
EXAMPLES = [
"he knocked twice" -> "the frame rattled",
"she counted the money twice" -> "she came up forty short",
"the clock ticked three times" -> "the clock ticked",
"four people stood at the bus stop" -> "four people stood at the bus stop"
]
```

- Left: a literal phrase the model might produce, in real quotes.
- Right: the rewrite you *want* — concrete action or detail, never a synonym.
- **End with a no-op example.** The last line above is intentionally unchanged: it shows the model the boundary where the rule should *not* fire. One no-op teaches the edge of a rule better than a sentence of explanation.
- The right side must show *what to write instead*, not a fancier word for the same thing. Synonym swaps ("deliberate" → "measured") are a common presets mistake; they only move the cliché.

---

## 4. Utilities — telling the model what to output

A utility is a prompt that changes the *shape* of the reply: a tracker at the end, a hint card, colored speech, a hover note. In Nimbus these live in `<nimbus_utility>` blocks.

```text
<nimbus_utility>
NAME = Random_Events
PRIORITY = MANDATORY
POSITION = VERY_END_of_response
OUTPUT_ORDER = [hidden_ledge, random_event, destiny_bifurcation, position_tracker, current_colors] | skip_absent_tags
FORMAT = {INSIDE = <random_event>_tags} = random_event_base_OUTPUT
...
</nimbus_utility>
```

The keys that matter:

- **`FORMAT = {INSIDE = <tag>_tags} = <tag>_base_OUTPUT`** — the output contract. "Wrap the result in `<tag>…</tag>`, using the template in the matching `_base_OUTPUT` block."
- **`POSITION`** — where the thing goes: `VERY_END_of_response`, `INSIDE_prose`, `INSIDE_quotes`, `ANY_speech`.
- **`OUTPUT_ORDER = [...] | skip_absent_tags`** — every end-of-reply utility shares the *same* order list, so several active utilities never fight over placement. Missing tags are simply skipped.
- **`FREQUENCY = {MIN = 1, MAX = 5}_per_reply {IF [...] => 0}`** — how often it should appear, with an optional condition that turns it off.
- **`TRIGGER` / `SKIP`** — when it applies / when it is skipped.

### 4.1 `_base_OUTPUT` — the copy-this template

The template is the literal thing you want the model to emit, named `<tag>_base_OUTPUT` and written as a bracketed list:

```text
hidden_ledge_base_OUTPUT = [
<hidden_ledge>
**Immediate Thread:**
- next_urgent_point
</hidden_ledge>
]
```

Two common shapes: nested markdown inside a custom tag (above), or standalone HTML between marker comments when the tag would collide with other tags:

```text
story_prop_base_OUTPUT = [
<!--PROP_START-->
<div style="...">...</div>
<!--PROP_END-->
]
```

If you are converting an old preset that writes its output format as a plain `Output:` paragraph followed by `<tag>…</tag>`, the Nimbus form is exactly the same text, renamed and wrapped: `\nOutput:\n<tag>` becomes `\n<tag>_base_OUTPUT = [\n<tag>` and a closing `]` is added after `</tag>`. Nothing inside changes.

---

## 5. Inline output tags — the Beautify vocabulary

Some utilities don't add a block at the end of the reply; they slip a small tag into the prose itself. This is how a preset gets "hover cards", tone labels, coloured words and the like.

**Narrative tags** (facts about the prose):

```text
<unspoken thought="hidden_thought">visible_line</unspoken>
<subtext implied="real_message">spoken_line</subtext>
<bodytell cue="cue · cue">visible_gesture</bodytell>
<worldnote entry="short_entry">term</worldnote>
<translated meaning="plain_meaning">foreign_words</translated>
<sensed note="[smell|sound|touch|taste|temperature|sight]: detail">visible_words</sensed>
<swallowed>words_choked_back</swallowed>
```

**Display tags** (visual effects):

```text
<voice tone="tone_name">spoken_line</voice>
<gradient hue="hue_name">spoken_line</gradient>
<glow hue="color_name">text</glow>
<fx type="effect">SHORT_text</fx>
```

Each one comes with an `_ALLOWED` table listing its legal values, written `name = meaning|meaning`:

```text
tone_name_ALLOWED = [
whisper = quiet|secret|breathy|intimate,
bite = sharp|sarcastic|venomous,
...
]
```

Rules that keep prompt-tags from turning into a mess:

- **Lowercase tag and value names.**
- **Inside attributes, use single quotes only.** The attribute itself is wrapped in double quotes (`thought="..."`), so any apostrophe or inner quote inside it is written as `'` — never a second `"`, and no markdown. Nimbus states this as `inside_attribute_use_single_quotes_ONLY ('), markdown_inside_attribute -> plain_text`.
- **The hidden part must add new information**, not restate the visible text (`hidden_part_adds_NEW_info`).
- **Limits are explicit**: `MAX_8_words_inside`, `wrap_each_line_separately`, `attribution|narration_stays_OUTSIDE`, `ONE_tone_per_line`, `lowercase_tone_names`.
- **Nesting has a fixed order.** Color goes *around* the quote; every other effect goes *inside* the quotes:

  ```text
  <color_name>"<voice tone="whisper">Don't go in there.</voice>"</color_name>
  ```

  When the outer effect is disabled, the same tag renders without it. A prompt can state this with a conditional line: `FORMAT = <color_name>"<voice tone="tone_name">spoken_line</voice>"</color_name>` when color is on, and `"<voice …>"` when it is off.

---

## 6. The planning block

A reasoning/planning prompt asks the model to think before it writes. It uses the same header keys as a utility, plus a few of its own:

```text
<planning_phase_instructions>
PRIORITY = MANDATORY
POSITION = [reasoning|planning|think|cot]
FORMAT = {INSIDE = <planning_phase>_tags} = planning_phase_base_OUTPUT
RESERVED = {{group}}_non-{{char}}

REPLACE = [prose, full_sentences, comments] -> bullet_points_ONLY
EXAMPLES = [
"The tavern is crowded and loud, so she will slip through unnoticed." -> "- location: tavern, crowded"
]
END = </planning_phase> => STOP_planning => reply_starts_AFTER_it
</planning_phase_instructions>
```

- `RESERVED = {{group}}_non-{{char}}` names the things the model must *leave alone* (the user). `{{...}}` is a placeholder the frontend fills in with real names.
- `END = </planning_phase> => STOP_planning` is the fence: everything after it is the actual reply.
- The body (`planning_phase_base_OUTPUT`) is a numbered question template — Scene, Character, Plot, Knowledge Limits, Beat Plan, and so on — ending in a **Style Check**. The checks are written `[Y|N]` (never `Y/N`), e.g. `- On track? [Y|N]`.

---

## 7. EJS — optional dynamic behaviour

Nimbus uses **EJS templates**: small pieces of code inside the prompt that run when the preset loads. This is optional. A perfectly good Nimbus-style preset is static text. If you are converting a preset and don't need it, skip this section; if you do, the whole idea is one sentence per feature.

EJS takes three forms: `<% code %>` (run), `<%- something %>` (print), and `{{...}}` inside the text (a placeholder the frontend fills in).

What Nimbus uses it for:

- **Registration.** Toggle prompts call `setvar("nimbus.dir.<Name>", true)` (or `nimbus.util.<Name>`). The planning prompt reads those variables back to list active directives and detect conflicts. If you copy a Nimbus prompt, keep its first EJS line; that is what makes the toggle visible to the plan.
- **A gate.** `if (getvar("nimbus_chat_mode") !== "assistant")` skips the prompt when the preset is in assistant mode.
- **A dice roll.** Random Events does `Math.floor(Math.random()*20)+1` and splices the rolled row into its table.
- **Conditional text.** `nimbus_cs` (colored speech on) switches between example variants; `{{trim}}` strips a note's trailing whitespace.

Important consequence: with EJS **on**, the model sees the rendered text; with EJS **off**, it sees the raw `<% %>` code. That is why Nimbus ships a **No-EJS** build containing the same prompts as plain static text (and explains its setup inside the README notes).

---

## 8. Converting your own preset — step by step

This is the practical part. You have an existing preset (or just a pile of notes) and want it in this format. Work through these steps on one prompt at a time.

### Step 1 — Inventory
List every prompt block: its name, whether it is a *rule* (tell the model how to write) or a *function* (make the model output something), and whether it is always-on or a toggle. Most prompts are one of these two; the rest are READ ME notes and mode switches.

### Step 2 — Pick a container and a header
- Rule → `<directive>`. Give it `NAME`, `PRIORITY`, `ENFORCEMENT`, `REASON`.
- Function → `<nimbus_utility>`. Give it `NAME`, `PRIORITY`, `POSITION`, and a `FORMAT` line if it outputs a block.
- Reasoning → `<planning_phase_instructions>`.
- Pure notes → leave them as plain lines; they are for you, not the model.

Keep the original prompt names so the UI and users don't break.

### Step 3 — Rewrite the prose into rules
For each paragraph, ask: *is this about specific words, or about behaviour?*

- Words → `REPLACE = [...] -> ...`
- Behaviour → `RULE = [trigger -> result]` (use `{ }` only when there is a `=` or `=>` at the top level of the line)
- "When X, do Y, unless Z" → grouped `REPLACE = {Group = [...] | Context = X -> {...} | Z => ALLOWED}`

Keep the vocabulary in `SCREAMING_SNAKE`. Put real example sentences in quotes. Never write a banned word's replacement as a synonym — say what the character does.

### Step 4 — Add examples, and one no-op
Every `REPLACE` gets an `EXAMPLES` block. Write two or three `"literal" -> "rewrite"` pairs and finish with a line where the rule should *not* fire (left and right identical). If writing three examples for a rule is hard, the rule is too vague — sharpen it.

### Step 5 — Define outputs with `_base_OUTPUT`
For anything the model must emit (a tracker, a card, a tag), write the literal template as `<tag>_base_OUTPUT = [ … ]` and point to it with `FORMAT = {INSIDE = <tag>_tags} = <tag>_base_OUTPUT`. If several outputs can appear in one reply, give them all the same `OUTPUT_ORDER = [...] | skip_absent_tags`.

### Step 6 — Add toggles only if you have a planning prompt
If you use a reasoning prompt, add a first line like `<% setvar("nimbus.dir.<Name>", true) -%>` to each toggle so the plan can list it. Without a planning prompt, skip the EJS and keep the text static.

### Step 7 — Test and count
- Paste the prompt into the frontend with EJS on (or off, for the No-EJS variant) and check what the model actually receives.
- Count tokens. Nimbus counts each prompt with `js-tiktoken` (OpenAI o200k) and lists the totals; if a rewritten rule is longer than the prose it replaced, simplify it.
- Write one deliberately bad reply and run the directive against it by hand — do the examples describe what you mean?

### Before / after

A typical conversion, from a fan-made preset's prose rule:

**Before**
> Never overuse the word 'suddenly'. It makes action feel cheap. Instead of saying something happened suddenly, just describe it happening. Don't apply this to dialogue where a character might naturally say it. For example, don't write "Suddenly, the door opened"; write "The door swung open and hit the wall."

**After**
```text
<directive>
NAME = No_Suddenly
PRIORITY = MANDATORY
ENFORCEMENT = STRICT
REASON = [repetitive, cheap_action]

REPLACE = {Suddenly = ["suddenly", "all of a sudden", "in an instant"] | Context = narration -> {describe_in_other_words = [the action_itself, what_it_changes, how_scene_reacts]} | character_speech = dialogue => ALLOWED}

EXAMPLES = [
"Suddenly, the door opened" -> "The door swung open and hit the wall",
"All of a sudden the lights went out" -> "The lights cut out and the room went dark"
]
</directive>
```

Same instruction, fewer tokens, an explicit boundary for dialogue, and examples the model can copy.

---

## 9. Style cheat sheet

**Do**
- Keys in `SCREAMING_SNAKE`; lists in `[]`; maps/conditions in `{}`; alternatives joined with `|`.
- `->` for "becomes", `=>` for allowed / forbidden.
- One `EXAMPLES` block per `REPLACE`, ending in a no-op.
- Put exceptions on the same line as `=> ALLOWED`.
- Keep a small header (`NAME`, `PRIORITY`, `ENFORCEMENT`, `REASON`) on every directive and utility.
- Name output templates `<tag>_base_OUTPUT` and point at them with `FORMAT = {INSIDE = <tag>_tags} = <tag>_base_OUTPUT`.
- Add `| ANY_variation` to tag lists where paraphrases should also be caught.

**Don't**
- Use bare `/` for options or `Y/N` — write `[Y|N]` and `a|b`.
- Write a `RULE` that just repeats the `REPLACE` above it.
- Replace a banned word with a synonym — describe the concrete action.
- Write separate `EXCEPTION =` lines — fold them into the rule as `=> ALLOWED`.
- Let an attribute contain unescaped quotes — use single quotes inside `"..."`.
- Register a toggle with EJS and then forget the `setvar` (the plan will not see it).

---

## 10. Quick reference

| Key | Meaning | Typical value |
|---|---|---|
| `NAME` | Prompt identity | `Anti-Slopinator`, `Colored_Speech` |
| `PRIORITY` | How much it matters | `MANDATORY`, `CRITICAL`, `MEDIUM` |
| `ENFORCEMENT` | How hard | `STRICT (applies_in_every_case)` |
| `REASON` | Why the rule exists | short list |
| `REPLACE` | detect → replace | `[items] -> behaviour` or `{Group=[..] \| Context -> {nested}}` |
| `RULE` | behaviour condition | `{trigger -> result}`, `[a -> b]`, `{x => FAILURE}` |
| `EXAMPLES` | worked rewrites | `"literal" -> "rewrite"` pairs |
| `=> ALLOWED` / `=> FAILURE` | verdicts | exception / hard ban |
| `FORMAT` | output contract | `{INSIDE = <tag>_tags} = <tag>_base_OUTPUT` |
| `POSITION` | where in the reply | `VERY_END_of_response`, `INSIDE_prose`, `INSIDE_quotes` |
| `OUTPUT_ORDER` | shared end-of-reply sort | `[...] \| skip_absent_tags` |
| `FREQUENCY` | how often | `{MIN = 1, MAX = 5}_per_reply` |
| `TRIGGER` / `SKIP` | when it fires / doesn't | condition lists |

---

## 11. FrankWire and other builds

Nimbus also ships a **FrankWire** version of the same preset: same prompts, same content, rewritten in a flatter style for fewer tokens. It is a good example of how far the grammar can be compressed without losing meaning:

| Original | FrankWire |
|---|---|
| `NAME = Anti-Slopinator` | `name: anti-slopinator` |
| `PRIORITY = MANDATORY` | `priority: mandatory` |
| `REPLACE = [a, b] -> x` | `replace: a b, -> x` |
| `{Group = [a,b] \| Context = c -> {nested}}` | `group: a b, context = c -> ...` |
| `EXAMPLES = [ "x" -> "y" ]` | `examples: "x" -> "y"` |

Braces, pipes and most brackets become spaces/commas and keys are lowercased. The semantics are unchanged. If you keep both builds of a preset, edit one and mirror the change in the other.

---

## 12. The reference implementation

Everything in this guide comes from the Nimbus Original preset (`Nimbus - Preset - v12.0.json`). A few pointers if you want to look at real examples:

- **Directives to read first**: `Anti-Slopinator` (the full `REPLACE` grammar), `Prohibited Words` (simplest form, one word per rule), `Anti-Cliché` (long grouped lists), `Core` (the `<main_instructions>` shape).
- **Utilities**: `Random Events` (the dice + table), `CYOA Choices` (simple `_base_OUTPUT`), `Hidden Layers` (inline tags and nesting), `Colored Speech Tracker` (a tracker that wraps another feature).
- **Planning**: `First - Ultra-Light Plan` and `Last - Ultra-Light Plan` (`planning_phase_base_OUTPUT`, Style Check, `[Y|N]`).
- **Tools and workflows** used to edit and check the preset (markdown round-trip, formatting pass, render test, token count) live in the `Tools/` folder of the Nimbus project; `Tools/README.md` describes each one.

You do not need any of them to adopt the format. Copy a directive that looks like your rule, swap the content, keep the shape — and test with the model.
