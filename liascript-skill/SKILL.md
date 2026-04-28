---
name: liascript-course
description: Create fully interactive, offline-capable online courses using LiaScript Markdown. Use this skill whenever users want to create educational content, online courses, e-learning materials, interactive tutorials, quizzes, presentations with animations, or any learning materials. Triggers include mentions of "course", "lesson", "tutorial", "quiz", "learning module", "educational content", "LiaScript", "OER" (Open Educational Resources), "SCORM", "interactive slides", "e-learning", or requests for teaching materials with animations, text-to-speech, or self-assessment. Also use when converting existing documents into interactive learning formats or when users want to add quizzes, surveys, or executable code blocks to educational content.
---

# LiaScript Course Creator

LiaScript is an extended Markdown dialect that transforms plain text into fully interactive, offline-capable online courses rendered directly in the browser. This skill enables creation of professional educational content with quizzes, animations, text-to-speech, executable code, and more.

## Quick Start

Every LiaScript course is a single Markdown file with a header comment containing metadata:

```markdown
<!--
author: Your Name
email: your@email.com
version: 1.0.0
language: en
narrator: US English Female

comment: A brief description of your course.
-->

# Course Title

First section content...

## Subsection

More content with interactive elements...
```

## Core Concepts

### Document Structure

- **Sections**: Created with `#` headings (each becomes a "slide")
- **Subsections**: Use `##`, `###`, etc. for nested content
- **Blocks**: Paragraphs, lists, tables, code, etc. separated by blank lines

### Local Sub-Titles (No TOC Entry)

Use underline syntax for headings that appear visually but are **not added to the table of contents**:

```markdown
## Section Title

Local Subsection
================

Local Sub-SubSection
--------------------
```

`=` creates a heading one level below the current section; `-` creates one two levels below.

### Three Display Modes

LiaScript supports three presentation modes users can switch between:
1. **Textbook**: All content visible, no animations
2. **Presentation**: Animations with text-to-speech narration
3. **Slides**: Animations without spoken text (captions shown)

---

## Semantic HTML Tags

### Multiple Headings on One Slide

Each `#` heading starts a new slide. To place multiple subheadings on the **same slide** without splitting it, wrap them in `<section>` or `<article>`:

```markdown
# Slide Title

<section>
## Part One

Content here...
</section>

<article>
## Part Two

More content here...
</article>
```

Use `<section>` for grouping related content, `<article>` for self-contained blocks. Both produce the same visual result — the difference is semantic.

### Preventing Markdown Parsing (`<lia-keep>`)

Wrap raw HTML in `<lia-keep>` to prevent LiaScript from parsing it as Markdown. Useful for complex HTML tables, custom styles, or any HTML where indentation and formatting must be preserved exactly:

```markdown
<lia-keep>
  <style>
    table, td { border: 1px solid black; padding: 8px; }
  </style>
  <table>
    <tr><td>Cell 1</td><td rowspan="2">Cell 2</td></tr>
    <tr><td>Cell 3</td></tr>
  </table>
</lia-keep>
```

---

## Quizzes

LiaScript provides powerful quiz types. Always place quiz elements on their own line with blank lines before/after.

### Text Input Quiz

```markdown
What is the capital of France?

[[Paris]]
```

### Single Choice Quiz

```markdown
What is 2 + 2?

[( )] 3
[(X)] 4
[( )] 5
```

### Multiple Choice Quiz

```markdown
Which are programming languages?

[[X]] Python
[[X]] JavaScript
[[ ]] HTML
[[ ]] CSS
```

### Selection Quiz (Dropdown)

Inline dropdown — wrap the correct option in parentheses:

```markdown
The sky is usually [[ (blue) | red | green ]].
```

Selections work inline within a sentence, not as a standalone block. Options are separated by `|` and the correct one is wrapped in `(...)`:

```markdown
Water consists of [[ (hydrogen) | oxygen | carbon ]] and oxygen atoms.
```

### Matrix Quiz

The header row defines the column labels (use `[[ ]]` double brackets to wrap the whole header). Each body row is a quiz vector:

- `( )` / `(X)` → **single-choice** (radio button) — only one answer per row
- `[ ]` / `[X]` → **multi-choice** (checkbox) — multiple answers per row

```markdown
[[male (der)] (female [die]) [neuter (das)]]
[    [X]           [ ]             [ ]     ]  Mann - German for man
[    ( )           (X)             ( )     ]  Frau - German for woman
[    [X]           [ ]             [ ]     ]  Junge - German for boy
[    ( )           ( )             (X)     ]  Mädchen - German for girl
```

Single-choice example (all rows use `( )`):

```markdown
[[Berlin] [Paris] [Rome]]
[  (X)      ( )    ( )  ] Germany
[  ( )      (X)    ( )  ] France
[  ( )      ( )    (X)  ] Italy
```

### Gap Text Quiz

Embed text-input and dropdown quizzes inline within any paragraph:

```markdown
The capital of France is [[Paris]] and the capital of Germany is [[Berlin]].

The fastest land animal is the [[ (cheetah) | lion | tiger ]].
```

### Gap Text in Any Block

Gap-text quizzes (`[[answer]]` and `[[(correct)|wrong|wrong]]`) work inside any Markdown block, not just paragraphs:

**Styled paragraph** — Markdown formatting wraps the inputs:

```markdown
__I (learn) [[ have been learning ]] English for seven years now.__
But last year I (not / work) [[ was not working ]] hard enough,
that's why my marks (not / be) _[[ were not ]]_ really that good.
```

**Blockquote** — attribution as a selection:

```markdown
> "The only way to do great work is to love what you do."
>
> -- By [[ Dieter Nuhr | (Steve Jobs) | Homer Simpson ]]
```

**Table** — entire rows of fill-in-the-blank:

```markdown
| Verb   | Person | Präsens  | Partizip II |
|--------|:------:|:--------:|:-----------:|
| gehen  | Ich    | [[ werde ]] | [[ gegangen ]] |
| sagen  | Du     | [[ wirst ]] | [[ gesagt ]]   |
```

**Alongside ASCII art** — quiz below a diagram:

````markdown
``` ascii
.----------.      .----------.
| ⭐       |      |  ⭐ ⭐   |
'----------'      '----------'
```

[[ 1 ]] + [[ 2 ]] = [[ 3 ]]
````

### Generic Quiz (Script-Driven)

Use `[[!]]` for fully custom quiz logic. There is **no input field** — the script itself decides whether the quiz is solved. The last expression must evaluate to `true` (correct) or `false` (incorrect):

```markdown
[[!]]
<script>
  Math.random() < 0.2
</script>
```

`@input` is only set when the learner clicks the **resolve** button (its value becomes `"true"`), not from any text field. Use `[[!]]` for challenges where the developer controls state externally, checks external APIs, or defines custom interaction via other scripts.

### Quiz Configuration

Add a comment **directly above the quiz options** (not above the question) to control behavior. Each attribute goes in its own comment:

```markdown
Are the options shuffled?

<!-- data-randomize -->
- [(X)] Yes
- [( )] No

What happens after 3 wrong answers?

<!-- data-max-trials="3" -->
[( )] Nothing
[(X)] The quiz auto-solves

Can you find the solution button?

<!-- data-solution-button="off" -->
[( )] YES
[(X)] NO
```

- `data-randomize` — shuffle option order on each load
- `data-max-trials="3"` — auto-solve after N wrong attempts
- `data-solution-button="off"` — hide the solve button entirely
- `data-solution-button="3"` — show solve button only after 3 failed attempts

### Quiz Hints & Explanations

Add hints with `[[?]]` and explanations with `***`:

```markdown
What year did WW2 end?

[[1945]]
[[?]] It was in the 1940s
[[?]] The war ended in Europe in May
***
World War 2 ended in 1945, with Victory in Europe 
Day on May 8th and Victory over Japan Day on September 2nd.
***
```

---

## Animations & Effects

### Basic Animations

Use `{{step}}` to show content at specific animation steps. Indent the tag with 4+ spaces so other Markdown renderers display it as code (readable fallback):

```markdown
     {{1}}
This appears on step 1.

     {{2}}
This appears on step 2.

     {{3-5}}
This appears on steps 3–5, then disappears.
```

### Grouped Animations

Wrap multiple blocks with a long line of asterisks (use 20+ asterisks as a horizontal rule). Place the animation tag on the line *above* the opening delimiter, with a blank line between the delimiter and content:

```markdown
            {{1-2}}
************************************

Everything in here appears together:

- Item 1
- Item 2
- A whole table or image

************************************
```

Alternatively, use `<section>` or `<article>` HTML tags as group delimiters:

```markdown
     {{2}}
<section>

Content block 1.

Content block 2.

</section>
```

### Inline Effects

Inline animations use single braces for both the step and the content — `{step}{content}`:

```markdown
This is {1}{visible on step 1} and {2}{this on step 2}.
```

A range hides the content after the end step:

```markdown
This {1-2}{appears at step 1, gone at step 3} continues.
```

### Combined Animation + Auto-Play TTS

Add `|>` to an animation step to both reveal the block AND read it aloud at that step:

```markdown
     {{1 |>}}
This appears at step 1 and is spoken automatically.

     {{2 |>}}
This appears at step 2 and is also spoken.
```

### Combined Animation + TTS

A single step number triggers both a visual reveal and spoken text at the same time:

```markdown
     {{1}}
This block appears at step 1.

--{{1}}--
And this is spoken aloud at step 1.
```

### CSS Transition Animations (animate.css)

Add a CSS class comment directly before the animated block (requires loading the stylesheet in the header):

```markdown
<!-- class="animate__animated animate__backInUp" -->
     {{1}}
This slides in from below at step 1.
```

Header setup:

```markdown
link: https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css
```

---

## Text-to-Speech & Comments

### Narrator Comments

Comments are spoken aloud in Presentation mode:

```markdown
--{{0}}--
This is spoken when the slide loads (step 0).

--{{1}}--
This is spoken when step 1 is triggered.
```

### Changing Voice

```markdown
--{{1 UK English Male}}--
This will be spoken in a British male voice.

--{{2 German Female}}--
Das wird auf Deutsch gesprochen.
```

### Playback Blocks

`{{|>}}` auto-plays the block when reached in Presentation mode. `{{!>}}` shows a click-to-play button instead:

```markdown
     {{|>}}
This entire paragraph will be read aloud automatically.

     {{!> Australian Female}}
This one only plays when the user clicks the speaker icon.
```

Group multiple blocks into one playback unit with `****`:

```markdown
     {{|>}}
************************************
This paragraph and the list below
are spoken together as one unit.

- Item one
- Item two

************************************
```

### Inline Playback

Use `{!>}{text}` for a play button inline — great for vocabulary or conjugation tables:

```markdown
{!>}{Hello} | {!> Deutsch Male}{Hallo} | {!> Russian Female}{Привет}
```

With a voice: `{!> UK English Male}{text}`. The `|>` variant auto-plays; `!>` requires a click.

### Hidden TTS Comments

Wrap a TTS comment inside an HTML comment to speak it aloud **without showing it** to the learner in any mode:

```markdown
<!-- --{{1}}--
This is spoken at step 1 but never displayed to the learner.
-->
```

Useful for adding narration that would be redundant or distracting as visible text.

### Available Voices

Common voices include:
- `US English Female`, `US English Male`
- `UK English Female`, `UK English Male`
- `German Female`, `German Male`  
- `French Female`, `French Male`
- `Spanish Female`, `Spanish Male`

See full list in `references/voices.md`.

---

## Multimedia

### Images

```markdown
![Alt text](url "Optional title/caption")
```

Control size with an inline style comment directly after the image tag (no blank line):

```markdown
![Alt text](url)<!-- style="width: 50%" -->
```

### Audio

```markdown
?[Audio description](url)
```

### Video

```markdown
!?[Video description](https://www.youtube.com/watch?v=VIDEO_ID)
```

Supports: YouTube, Vimeo, PeerTube, DailyMotion, TeacherTube, and direct video files.

### Embedded Content (iframes)

```markdown
??[Description](https://example.com/interactive-widget)
```

### QR Codes

Name a link `qr-code` to render it as a QR code:

```markdown
[qr-code](https://LiaScript.github.io)
```

Add an optional caption as the link title:

```markdown
[qr-code](https://LiaScript.github.io "Scan to visit the LiaScript website")
```

### Course Preview Cards

Name a link `preview-lia` to render a rich preview card for another LiaScript course (uses the raw GitHub URL):

```markdown
[preview-lia](https://raw.githubusercontent.com/LiaScript/docs/master/README.md)
```

### Galleries

Place multiple media items in a single paragraph (no blank lines between them):

```markdown
![Image 1](url1)
![Image 2](url2)
![Image 3](url3)
```

Mix images, audio, and video freely in one gallery:

```markdown
![Photo](img.jpg)
?[Audio](audio.mp3)
!?[Video](https://www.youtube.com/watch?v=VIDEO_ID)
```

---

## Tables & Visualizations

### Basic Table

```markdown
| Header 1 | Header 2 | Header 3 |
|:---------|:--------:|---------:|
| Left     | Center   |    Right |
| Data     |   Data   |     Data |
```

### Data Visualization

Tables automatically become charts based on their data shape. Users can toggle between table and chart view.

**Auto-detected chart types:**

| Table shape | Chart type |
|---|---|
| First column is text, one numeric column | BarChart |
| First column is text, many numeric columns | Radar or Parallel |
| First column is numeric, no duplicates | LinePlot |
| First column is numeric, with duplicates | ScatterPlot |
| Two columns only | PieChart |
| Coordinate-like header + first column | HeatMap |

**Force a specific chart type** with a comment before the table:

```markdown
<!-- data-type="BarChart" -->
| Language | Users |
|----------|------:|
| Python   |   100 |
| JS       |    80 |
| Rust     |    40 |
```

Supported `data-type` values: `LinePlot`, `ScatterPlot`, `BoxPlot`, `BarChart`, `Radar`, `PieChart`, `Funnel`, `HeatMap`, `Parallel`, `Graph`, `Sankey`, `Map`.

**Customize labels and display:**

```markdown
<!--
data-type="LinePlot"
data-title="Revenue over Time"
data-xlabel="Year"
data-ylabel="USD (millions)"
data-show
-->
| Year | Revenue |
|-----:|--------:|
| 2020 |      12 |
| 2021 |      18 |
| 2022 |      27 |
```

- `data-title` — chart title
- `data-xlabel` / `data-ylabel` — axis labels
- `data-show` — open in chart view by default instead of table view
- `data-transpose` — swap rows and columns

**Map visualization** requires a GeoJSON source:

```markdown
<!-- data-type="map" data-src="https://code.highcharts.com/mapdata/custom/europe.geo.json" -->
| Country | Value |
|---------|------:|
| Germany |    82 |
| France  |    67 |
```

---

## Reactive Scripts (`<script>` Inline Elements)

Inline `<script>` tags are interactive elements — they render their return value directly in the page and re-execute whenever their inputs change.

### Interactive Inputs

Attach an `input` attribute to turn the script into a UI control. The current value is available as `@input`:

```markdown
Slider: <script input="range" min="0" max="100" value="50" output="myVal">@input</script>

Text:   <script input="text" value="hello">
"You typed: @input"
</script>

Number: <script input="number" min="0" max="1000" value="1">
let i = @input
"Square: " + i * i
</script>
```

Common `input` types: `range`, `text`, `number`, `button`, `submit`, `select`.

### Linking Scripts Together

Use `output="name"` on one script and `@input(\`name\`)` in another. The second script re-runs whenever the first changes:

```markdown
$a =$ <script input="range" min="1" max="10" value="2" output="a">@input</script>
$b =$ <script input="range" min="1" max="10" value="3" output="b">@input</script>

<script run-once>
"Result: " + (@input(`a`) * @input(`b`))
</script>
```

`run-once` means the script only re-executes when its referenced `@input(...)` values change, not on every page render.

### Return Types

The last expression determines what is rendered:

```markdown
<!-- plain string -->
<script>"Hello World"</script>

<!-- HTML -->
<script>"HTML: <b>bold text</b>"</script>

<!-- LiaScript Markdown -->
<script>"LIASCRIPT: ## Dynamic Heading"</script>
```

### Async Results (`send.lia`)

For async operations (fetch, setTimeout), return `"LIA: wait"` immediately and send the result later:

```markdown
<script>
fetch("https://api.example.com/data")
  .then(r => r.json())
  .then(d => send.lia("LIASCRIPT: **" + d.value + "**"))
  .catch(() => send.lia("error loading data"))

"LIA: wait"
</script>
```

---

## Code Blocks

### Syntax Highlighted Code

````markdown
```python
def hello():
    print("Hello, World!")
```
````

### Executable Code

Attach a `<script>@input</script>` tag directly after the code block (no blank line) to make it runnable:

````markdown
```javascript
var x = 5 + 3;
console.log("5 + 3 =", x);
// the last expression is the return value shown below the output
x;
```
<script>@input</script>
````

The **last expression** in the block is used as the return value displayed beneath the console output. Since `console.log` returns `undefined`, always end with a meaningful value or omit it if you only care about `console.log` output.

For Python and other languages, import a template from LiaTemplates:

````markdown
<!--
import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md
-->

```python
print("Hello from Python!")
```
@Pyodide.eval
````

### Code Projects (Multiple Files)

Name each file by adding the filename after the language tag. Use `@input(0)`, `@input(1)` etc. to reference each file by index:

````markdown
```html  index.html
<!DOCTYPE html>
<html>
<head><script src="script.js"></script></head>
<body><h1 id="demo">Hello</h1></body>
</html>
```
```javascript  script.js
document.getElementById("demo").innerHTML = "Changed!";
```
<script>
  // files are available as @input(0) and @input(1)
  @input(0)
</script>
````

Hidden files (prefixed with `-`) are included in execution but not shown to the learner:

````markdown
```javascript  -helper.js
function greet(name) { return "Hello, " + name + "!"; }
```
```javascript  main.js
console.log(greet("World"));
```
<script>@input(0)\n@input(1)</script>
````

---

## SVG Graphics

### Inline SVG

Write raw `<svg>` tags directly in the Markdown — LiaScript renders them as vector graphics:

```markdown
<svg viewBox="0 0 200 100">
  <circle cx="50" cy="50" r="40" fill="lightblue" stroke="blue" stroke-width="2"/>
  <text x="50" y="55" font-size="10" text-anchor="middle">Circle</text>

  <rect x="110" y="10" width="80" height="80" fill="lightgreen" stroke="green" stroke-width="2"/>
  <text x="150" y="55" font-size="10" text-anchor="middle">Rectangle</text>
</svg>
```

SVG scales to full available width automatically.

### Embedding LiaScript Inside SVG (`<foreignObject>`)

Use `<foreignObject>` to place rendered Markdown or math at specific coordinates inside an SVG. Always define `x`, `y`, `width`, and `height`:

```markdown
<svg viewBox="0 0 280 200">

<foreignObject x="130" y="0" width="150" height="80">
Circumference:

$$C = 2 \pi r$$
</foreignObject>

<circle cx="100" cy="100" r="80" fill="lightblue" stroke="blue" stroke-width="2"/>
<line x1="100" y1="100" x2="180" y2="100" stroke="red" stroke-width="2"/>

<foreignObject x="55" y="110" width="100" height="80">
Area:

$$A = \pi r^2$$
</foreignObject>

</svg>
```

Any LiaScript content works inside `<foreignObject>`: math, animations, quizzes, or even other SVGs.

---

## ASCII Art Diagrams

LiaScript renders ASCII diagrams beautifully. Use ` ```ascii ` or open the block with 10+ backticks:

````markdown
```ascii
    +--------+     +--------+
    | Client |---->| Server |
    +--------+     +--------+
         |              |
         v              v
    +--------+     +--------+
    | Cache  |     |   DB   |
    +--------+     +--------+
```
````

### Styling

Add a `<!-- style="..." -->` comment before the block to control size, alignment, or SVG colors:

````markdown
<!-- style="max-width: 400px; stroke: green;" -->
```ascii
A ----> B ----> C
```
````

### Title / Caption

Add a title after the language tag — it renders as a caption below the diagram:

````markdown
```ascii  Fig.: System Architecture
+--------+     +--------+
| Client |---->| Server |
+--------+     +--------+
```
````

### Embedding LiaScript Elements

Place LiaScript content inside double quotes `"..."` within the ASCII art. Quoted content is rendered as a `foreignObject` overlaid on the diagram — use it for inline animations, math, or executable code:

````markdown
```ascii
 😀                                        😐
  |      "{1}{_How are you?_}"             |
  +---------------------------------------->|
  |      "{2}{**Need to do math**}"        |
  |<----------------------------------------+
  | "              {{3}}                 " |
  | "$$                                  " |
  | "  x = \sqrt[3]{y}                   " |
  | "$$                                  " |
  +---------------------------------------->|
```
````

- Single-line: `"content"` — one quoted string per line
- Multi-line block: multiple `"..."` lines starting at the **same horizontal position** form a block
- The longest line defines the block width

---

## Surveys

Surveys are quizzes without a correct answer. Use **4-space indentation** (or a list with `-`) for all survey options.

### Single-Choice Survey

Use a number or label inside `(...)` as the variable identifier:

```markdown
How satisfied are you?

    [(1)] Very satisfied
    [(2)] Satisfied
    [(3)] Neutral
    [(4)] Unsatisfied
```

Or use descriptive labels (shown as categorical values in classroom mode):

```markdown
How satisfied are you?

- [(very good)]      I like it very much
- [(good)]           It is ok
- [(bad)]            I don't like it
- [(something else)] I am not sure
```

### Multiple-Choice Survey

```markdown
What topics interest you?

    [[AI]]
    [[Web Development]]
    [[Data Science]]
    [[Mobile Apps]]
```

### Text Survey (Single Line)

Use at least 3 underscores as the placeholder. Must be indented 4 spaces:

```markdown
What is your reaction?

    [[___]]
```

### Text Survey (Textarea / Multi-Line)

Repeat `___` groups (separated by spaces) to get a multi-line textarea — the number of groups sets the number of rows:

```markdown
Please describe your opinion in a few sentences:

    [[___ ___ ___ ___]]
```

---

## Tasks / Checklists

```markdown
- [X] Completed task
- [ ] Incomplete task  
- [ ] Another task
```

---

## Formulas (LaTeX)

### Inline Math

```markdown
The formula $E = mc^2$ changed physics.
```

### Block Math

```markdown
$$
\int_0^\infty e^{-x^2} dx = \frac{\sqrt{\pi}}{2}
$$
```

---

## Footnotes

Attach a marker in the text and define the body at the end of the section. The marker can be a number, word, or emoji:

```markdown
Something[^1] important[^2] to note[^🦶].

[^1]: **Something** is a concept in ontology referring to any entity.

[^2]: > Blockquotes and other Markdown elements work inside footnotes too.

[^🦶]: Any marker works — numbers are just a convention.
```

Clicking a footnote marker opens it in a modal. In Textbook mode footnotes are shown inline at the bottom of the section.

**Inline footnote** — for short single-line notes, skip the definition block:

```markdown
See the W3C spec[^spec](The Web standard defining HTML5 semantics).
```

### Formula Macros

**Local** — define inside a formula, valid only within that expression:

```markdown
$ \def\foo{x^2} \foo + \foo $

$ \gdef\bar#1{#1^2} \bar{y} + \bar{y} $
```

**Global** — define in the course header with `formula:`, reusable in all formulas. The first word is the macro name (leading `\` optional), the rest is the body:

```markdown
<!--
author: Your Name

formula:  foo   {x^2}
formula:  \bar  {#1^2}
-->

$ \foo + \foo $

$ \bar{y} + \bar{y} $
```

### Chemical Formulas

Use `\ce{...}` inside standard math delimiters — no imports needed, mhchem is built in:

```markdown
Inline: $\ce{H2O}$

Block:
$$\ce{CO2 + C -> 2 CO}$$

$$\ce{Hg^2+ ->[I-] HgI2 ->[I-] [Hg^{II}I4]^2-}$$
```

---

## Text Formatting Extensions

Beyond standard Markdown, LiaScript adds:

### Extra Inline Styles

```markdown
~~underline~~
~~~strikethrough and underline~~~
^superscript^
```

All combinable with standard bold/italic: `**~~bold underline~~**`, `*^italic superscript^*`

### Typography Shortcuts

```markdown
-- en dash
--- em dash
... ellipsis (→ Unicode …)
```

Single and double quotes are auto-converted to typographic curly quotes based on the course `language:` setting. To override per-block use `<q lang="de">...</q>`.

### Arrow Shortcuts

```markdown
-> ->> >-> <- <-< <<- <-> => <= <=>
--> <-- <--> ==> <== <==>
~> <~
```

### Smiley Shortcuts

```markdown
:-) ;-) :-D :-O :-( :-| :-/ :-P :-* :') :'(
```

---

## Metadata Reference

Essential header fields:

```markdown
<!--
author:   Name (required for credit)
email:    email@example.com
version:  1.0.0 (major.minor.patch)
language: en (UI language: en, de, fr, es, etc.)
narrator: US English Female (TTS voice)

comment:  Course description for preview cards

logo:     URL to course logo/image
icon:     URL to custom icon

mode:     Presentation (default mode)
dark:     true (default to dark theme)

classroom: disable (hide the real-time classroom button)
sharing:   false (hide the share button)

persistent: true (keep slide DOM alive when navigating away)

translateWithGoogle: false (disable Google auto-translation)
translation: Deutsch translations/German.md (link to translated version)

font:       Noto Sans, Roboto (load Google Fonts by name)
repository: https://github.com/user/repo (link to course source)
edit:       true (show edit button linking to the live editor with the course source loaded)

import:   URL to import macros from another course
import:   URL to a second template (multiple allowed)
link:     URL to external CSS
link:     URL to a second stylesheet (multiple allowed)
script:   URL to external JavaScript
script:   URL to a second script (multiple allowed)

@onload
// JS executed once when the course initializes
@end
-->
```

---

## Best Practices for Course Creation

### 1. Structure First
- Plan your sections before writing content
- Each `#` section = one "slide" or learning unit
- Use `##` subsections to organize within slides

### 2. Progressive Disclosure
- Use animations to reveal content gradually
- Don't overwhelm learners with too much at once
- `     {{1}}`, `     {{2}}` (indented 4+ spaces) to sequence information

### 3. Active Learning
- Add quizzes after each major concept
- Use hints and explanations generously
- Mix quiz types for engagement

### 4. Accessibility
- Provide alt text for images
- Use narrator comments for audio description
- Structure content logically with headings

### 5. Engagement
- Include multimedia where relevant
- Add ASCII diagrams for technical concepts
- Use galleries for visual topics

### 6. Testing Your Course
- Preview at: https://liascript.github.io/course/?YOUR_URL
- Use the LiveEditor: https://liascript.github.io/LiveEditor/
- Test all three display modes

---

## Output Guidelines

When generating LiaScript courses:

1. **Always include a complete header** with author, language, narrator, and comment
2. **Use proper blank line spacing** - LiaScript is whitespace-sensitive
3. **Test quiz syntax carefully** - brackets and parentheses must be exact
4. **Include narrator comments** for key explanations (improves accessibility)
5. **Add hints to quizzes** to help struggling learners
6. **Use animations sparingly** - they should enhance, not distract
7. **Save as `.md` file** - the course IS the Markdown file

For complex features (macros, custom scripts, imports), consult `references/advanced.md`.
