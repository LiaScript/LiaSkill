# LiaScript Course Templates

Ready-to-use templates for common course types. Copy and customize for your needs.

## Basic Course Template

```markdown
<!--
author:   Your Name
email:    your@email.com
version:  1.0.0
language: en
narrator: US English Female

comment:  A brief course description that appears on preview cards.

logo:     https://your-logo-url.png
-->

# Course Title

Welcome to this course! 

--{{0}}--
Hello and welcome! In this course, you will learn about [topic]. 
Let's get started with the basics.

## Learning Objectives

By the end of this course, you will be able to:

{{1}}
- Understand the fundamentals of [topic]

{{2}}
- Apply [skill] in practical scenarios

{{3}}
- Evaluate and analyze [concept]

## Section 1: Introduction

Content for the first section...

### Key Concept

--{{0}}--
This is an important concept that forms the foundation of everything else.

Explanation of the key concept with examples.

### Quick Check

What is the main idea of [concept]?

[( )] Incorrect option A
[(X)] Correct answer
[( )] Incorrect option B
[[?]] Think about what we just discussed
***
Explanation of why this is the correct answer.
***

## Section 2: Deep Dive

More detailed content...

## Summary

Key takeaways from this course:

1. First main point
2. Second main point  
3. Third main point

## Final Quiz

<!-- data-randomize -->
Question 1: ...

[(X)] Correct
[( )] Wrong
[( )] Wrong

Question 2: ...

[[correct answer]]
[[?]] Hint for this question
```

---

## Programming Tutorial Template

```markdown
<!--
author:   Your Name
version:  1.0.0
language: en
narrator: US English Male

import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/main/README.md

comment:  Learn [programming language] through hands-on exercises.
-->

# Learn [Language] Programming

## Getting Started

### Your First Program

--{{0}}--
Let's write your first program! The classic "Hello, World!" example.

```python
print("Hello, World!")
```
@Pyodide.eval

{{1}}
Try modifying the message above and running it again!

### Variables

```python
# Try changing these values
name = "Alice"
age = 25
print(f"My name is {name} and I am {age} years old.")
```
@Pyodide.eval

### Exercise: Variables

Create variables for your own name and age, then print them.

```python
# Your code here
name = 
age = 
print(f"My name is {name} and I am {age} years old.")
```
@Pyodide.eval

### Check Your Understanding

What will this code print?

```python
x = 5
y = 3
print(x + y)
```

[( )] 53
[(X)] 8
[( )] "x + y"
***
Variables x and y contain numbers, so + performs addition: 5 + 3 = 8
***

## Functions

### Defining Functions

```python
def greet(name):
    return f"Hello, {name}!"

# Call the function
message = greet("World")
print(message)
```
@Pyodide.eval

### Practice: Write a Function

Write a function that calculates the area of a rectangle.

```python
def rectangle_area(width, height):
    # Your code here
    pass

# Test it
print(rectangle_area(5, 3))  # Should print 15
```
@Pyodide.eval
```

---

## Language Learning Template

```markdown
<!--
author:   Your Name
version:  1.0.0
language: en
narrator: US English Female

comment:  Learn basic [language] vocabulary and phrases.
-->

# Basic [Language] Course

## Greetings

### Common Phrases

--{{0 [Target Language] Female}}--
[Phrase in target language]

| [Language] | English | Audio |
|------------|---------|-------|
| Hola | Hello | {{!> Spanish Female}}{Hola} |
| Buenos días | Good morning | {{!> Spanish Female}}{Buenos días} |
| Buenas noches | Good night | {{!> Spanish Female}}{Buenas noches} |

### Practice

Match the greeting with its meaning:

[ [Hello] [Good morning] [Goodbye] ]
[   (X)       ( )          ( )     ] Hola
[   ( )       (X)          ( )     ] Buenos días  
[   ( )       ( )          (X)     ] Adiós

### Conversation Practice

--{{0}}--
Listen to the conversation and answer the questions.

??[Dialogue](https://example.com/audio/dialogue1.mp3)

What was the first greeting used?

[[Hola]]

## Vocabulary

### Numbers 1-10

| Number | [Language] | 
|--------|-----------|
| 1 | uno |
| 2 | dos |
| 3 | tres |
| 4 | cuatro |
| 5 | cinco |

### Quiz: Numbers

How do you say "3" in [language]?

[( )] uno
[( )] dos
[(X)] tres
[( )] cuatro
```

---

## Science/Math Template

```markdown
<!--
author:   Your Name
version:  1.0.0
language: en
narrator: US English Female

comment:  Understanding [scientific concept] through visual explanations.
-->

# Understanding [Topic]

## The Fundamentals

### Key Formula

--{{0}}--
The most important equation in this topic is shown below.

$$
E = mc^2
$$

Where:
- $E$ is energy
- $m$ is mass  
- $c$ is the speed of light

### Visualization

```ascii
    Energy
      ^
      |      /
      |     /
      |    /
      |   /
      |  /
      | /
      |/____________> Mass
```

### Interactive Calculator

Calculate the energy for a given mass:

Mass (kg): <script input="number" value="1" output="mass">@input</script>

Energy = <script>
let m = @input(`mass`);
let c = 299792458; // speed of light
let E = m * c * c;
E.toExponential(3) + " Joules"
</script>

### Check Your Understanding

If you double the mass, what happens to the energy?

[( )] It stays the same
[(X)] It doubles
[( )] It quadruples
[( )] It halves
[[?]] Look at the formula - energy is directly proportional to mass.
***
Since $E = mc^2$, energy is directly proportional to mass. 
Double the mass means double the energy.
***

## Worked Examples

### Example 1

Problem: Calculate the energy of 2 kg of matter.

{{1}}
**Step 1:** Identify known values
- $m = 2$ kg
- $c = 3 \times 10^8$ m/s

{{2}}
**Step 2:** Apply the formula
$$E = mc^2 = 2 \times (3 \times 10^8)^2$$

{{3}}
**Step 3:** Calculate
$$E = 2 \times 9 \times 10^{16} = 1.8 \times 10^{17} \text{ J}$$
```

---

## Quiz-Heavy Assessment Template

```markdown
<!--
author:   Your Name
version:  1.0.0
language: en
narrator: US English Female

comment:  Self-assessment quiz on [topic].
-->

# [Topic] Assessment

## Instructions

--{{0}}--
This assessment contains 10 questions covering the key concepts from this unit.
Take your time and use the hints if you need them.

- Complete all questions
- You can retry questions
- Hints are available for each question

## Part 1: Multiple Choice

<!-- data-max-trials="2" -->
**Question 1:** [Question text]

[( )] Option A
[(X)] Option B (correct)
[( )] Option C
[( )] Option D
[[?]] Hint for question 1
***
Explanation of the correct answer.
***

<!-- data-max-trials="2" -->
**Question 2:** [Question text]

[[X]] Correct option 1
[[ ]] Wrong option
[[X]] Correct option 2
[[ ]] Wrong option
[[?]] Remember: multiple answers may be correct!

## Part 2: Fill in the Blank

**Question 3:** The capital of France is [[Paris]].

**Question 4:** Complete the sentence:

Water boils at [[100]] degrees [[ Celsius | (Fahrenheit) | Kelvin ]] at sea level.

## Part 3: Matching

**Question 5:** Match the terms with their definitions:

[ [Term A] [Term B] [Term C] ]
[   (X)      ( )      ( )   ] Definition of A
[   ( )      (X)      ( )   ] Definition of B
[   ( )      ( )      (X)   ] Definition of C

## Results

Congratulations on completing the assessment! 

Review any questions you found difficult and revisit the relevant course sections.
```

---

## Tips for Using Templates

1. **Customize the header** with your information
2. **Adjust the narrator voice** to match your language
3. **Add/remove sections** based on your content needs
4. **Include media** (images, videos, audio) where helpful
5. **Test all quizzes** to ensure correct answers work
6. **Preview your course** at https://liascript.github.io/course/
