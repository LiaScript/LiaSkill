# LiaScript Advanced Reference

This document covers advanced LiaScript features including macros, scripting, imports, and complex quiz configurations.

## Table of Contents

1. [Macros](#macros)
2. [Scripting](#scripting)
3. [Importing Courses](#importing-courses)
4. [Quiz Configuration](#quiz-configuration)
5. [Code Execution Templates](#code-execution-templates)
6. [Styling & Attributes](#styling--attributes)
7. [HTML Integration](#html-integration)

---

## Macros

Macros are reusable text substitutions defined in the header.

### Simple Macros

```markdown
<!--
@author: Dr. Jane Smith

@greeting: Hello and welcome to this course!

@important: **⚠️ Important:** 
-->

# My Course

@greeting

@important This concept is crucial for the exam.
```

### Parameterized Macros

```markdown
<!--
@highlight: <span style="background: @0; padding: 2px 5px;">@1</span>

@youtube: !?[Video](@0)
-->

# Examples

This is @highlight(yellow,highlighted text) in the paragraph.

Watch this explanation:
@youtube(https://www.youtube.com/watch?v=dQw4w9WgXcQ)
```

### Multi-line Macros

```markdown
<!--
@note
<div class="note">

**📝 Note:** @0

</div>
@end
-->

@note(This is an important note that spans multiple lines and can contain **formatting**.)
```

---

## Scripting

LiaScript supports inline JavaScript for dynamic content.

### Basic Scripts

```markdown
The result is: <script>42 * 2</script>

Today's date: <script>new Date().toLocaleDateString()</script>
```

### Scripts with Input

```markdown
Enter a number: <script input="number" value="5">
@input * @input
</script>
```

### Persistent Scripts

Scripts can reference each other using output IDs:

```markdown
Base value: <script output="base" input="range" min="1" max="100">
@input
</script>

Doubled: <script>@input(`base`) * 2</script>

Squared: <script>Math.pow(@input(`base`), 2)</script>
```

### Script Attributes

| Attribute | Description |
|-----------|-------------|
| `input` | Input type: number, range, text, checkbox, radio |
| `value` | Default input value |
| `output` | ID for referencing this script's result |
| `run-once` | Execute only once, cache result |
| `modify` | Allow users to edit the script code |

---

## Importing Courses

Import macros and styles from other LiaScript courses:

```markdown
<!--
import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/main/README.md

import: https://raw.githubusercontent.com/LiaPlayground/LiaScript_Tutorial_Kigali/main/README.md
-->
```

### Popular Template Imports

| Template | URL | Description |
|----------|-----|-------------|
| Pyodide | `LiaTemplates/Pyodide` | Run Python in browser |
| Processing | `LiaTemplates/processing` | Processing.js graphics |
| Algebrite | `LiaTemplates/Algebrite` | Computer algebra |
| mermaid | `LiaTemplates/mermaid` | Mermaid diagrams |
| vtk | `LiaTemplates/vtk` | 3D visualization |

Usage after import:
```markdown
```python
print("Hello from Python!")
for i in range(5):
    print(f"Count: {i}")
```
@Pyodide.eval
```

---

## Quiz Configuration

### Quiz Attributes

Control quiz behavior with HTML comment attributes:

```markdown
<!-- data-randomize data-max-trials="3" -->
What is 2+2?

[( )] 3
[(X)] 4
[( )] 5
```

Available attributes:

| Attribute | Values | Description |
|-----------|--------|-------------|
| `data-randomize` | (flag) | Shuffle options |
| `data-max-trials` | number | Auto-solve after N wrong attempts |
| `data-solution-button` | on/off/number | Control solution button visibility |
| `data-hint-button` | on/off/number | Control hint button visibility |
| `data-show-partial-solution` | true/false | Highlight correct/incorrect in matrix quizzes |
| `data-score` | number | SCORM scoring weight |

### Custom Quiz Validation (JavaScript)

```markdown
What is the answer to life, the universe, and everything?

[[42]]
<script>
  // @input is the user's answer
  let answer = @input.trim().toLowerCase();
  
  if (answer === "42" || answer === "forty-two" || answer === "forty two") {
    true  // Correct
  } else if (answer.includes("4") && answer.includes("2")) {
    "Getting warmer! It's just the number."
  } else {
    false  // Incorrect
  }
</script>
```

---

## Code Execution Templates

### JavaScript (Built-in)

````markdown
```javascript
console.log("Hello!");
```
<script>@input</script>
````

### HTML Preview

````markdown
```html
<button onclick="alert('Clicked!')">Click me</button>
```
@Eval.runHTML
````

### Custom Execution with Output

````markdown
```python  main.py
x = 10
y = 20
print(f"Sum: {x + y}")
```
```text  -output
```
<script>
  // Send to external API, process, etc.
  send.handle("output").exec();
</script>
````

---

## Styling & Attributes

### Block-level Styling

Apply CSS to entire blocks:

```markdown
<!-- style="color: red; font-size: 1.5em;" -->
This entire paragraph is red and larger.

<!-- style="background: #f0f0f0; padding: 1em; border-radius: 8px;" -->
This is a styled box with padding and rounded corners.
```

### Inline Styling

```markdown
This word is <!-- style="color: blue;" -->blue<!-- style -->  normal again.
```

### Custom Classes

Define in header, use in content:

```markdown
<!--
link: https://your-styles.css

style: 
  .warning { 
    background: #fff3cd; 
    border-left: 4px solid #ffc107; 
    padding: 1em; 
  }
-->

<!-- class="warning" -->
This is a warning message!
```

---

## HTML Integration

### Inline HTML

```markdown
This is <b>bold</b> and <span style="color:red">red</span>.
```

### Block HTML

```markdown
<div style="display: flex; gap: 1em;">

![Image 1](url1)

![Image 2](url2)

</div>
```

### Preserving Raw HTML

Use `<lia-keep>` to prevent LiaScript parsing:

```markdown
<lia-keep>
<table border="1">
  <tr><td>Raw HTML table</td></tr>
</table>
</lia-keep>
```

---

## Special Elements

### Footnotes

```markdown
This has a footnote[^1] and another[^note].

[^1]: First footnote content.
[^note]: Named footnote content.
```

### Abbreviations

```markdown
The HTML specification is maintained by the W3C.

*[HTML]: Hyper Text Markup Language
*[W3C]: World Wide Web Consortium
```

### Details/Summary (Collapsible)

```markdown
<details>
<summary>Click to expand</summary>

Hidden content that appears when expanded.

- Can include
- Any markdown

</details>
```

---

## Exporting Courses

LiaScript courses can be exported using the CLI exporter:

```bash
npx @liascript/exporter -i course.md -o output/ --format scorm
```

Export formats:
- `scorm` - SCORM 1.2 package for LMS
- `scorm2004` - SCORM 2004 package
- `ims` - IMS Content Package
- `pdf` - PDF document
- `web` - Standalone web folder

---

## JSON Model (For AI Generation)

LiaScript provides a JSON schema for generating courses programmatically. Use the `@liascript/markdownify` npm package:

```javascript
import liascriptify from '@liascript/markdownify'

const course = {
  meta: {
    author: "AI Assistant",
    language: "en"
  },
  sections: [
    {
      title: "Introduction",
      indent: 1,
      body: [
        "Welcome to this course!",
        {
          type: "Quiz",
          quizType: "single-choice",
          body: ["Option A", "Option B", "Option C"],
          solution: 1
        }
      ]
    }
  ]
}

const markdown = await liascriptify(course)
```

This is useful for programmatic course generation or AI pipelines.
