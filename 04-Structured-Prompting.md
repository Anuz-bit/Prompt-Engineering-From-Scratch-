# Module 4: Structured Prompting

> "A well-structured prompt is easier for both humans and AI to understand."

---

# 🎯 Learning Objectives

By the end of this module, you'll learn:

- Why prompt structure matters
- Using Markdown
- Using XML tags
- Using JSON
- Using delimiters
- Creating reusable prompt templates

---

# Why Structure Matters

Imagine receiving two assignments.

### ❌ Assignment 1

```text
Read this article summarize it in bullets mention important facts keep it under 200 words also explain difficult words.
```

Hard to read, easy to misunderstand.

---

### ✅ Assignment 2

```text
Task:
Summarize the article.

Requirements:
- Under 200 words
- Bullet points
- Explain difficult words
```

Same request.

Much clearer.

AI prefers clarity just like humans do.

---

# 1. Markdown

Markdown is the easiest way to organize prompts.

### Example

```markdown
# Task

Explain Binary Search.

## Audience

Beginner programmers

## Requirements

- Use simple language
- Include an example
- Keep it under 300 words
```

### Why Use Markdown?

- Easy to read
- Easy to edit
- Great for long prompts
- Supported by almost every AI model

---

# 2. XML Tags

XML separates different sections using tags.

### Example

```xml
<role>
You are a Python instructor.
</role>

<task>
Explain decorators.
</task>

<constraints>
Use beginner-friendly language.
</constraints>
```

### Why Use XML?

Useful when prompts become large and contain multiple instructions.

---

# 3. JSON

JSON is commonly used when AI needs to generate structured data.

### Example

```json
{
  "task": "Summarize the article",
  "length": "150 words",
  "format": "bullet points"
}
```

You'll use JSON extensively in AI applications and APIs.

---

# 4. Delimiters

Delimiters clearly separate instructions from input.

Common delimiters:

```text
"""
"""

---
---

<<< >>>

<document>

</document>
```

### Example

```text
Summarize the text below.

"""

Artificial Intelligence is transforming healthcare...

"""
```

This prevents confusion between instructions and content.

---

# 5. Sections

Breaking prompts into sections improves readability.

Instead of:

```text
Explain Docker to beginners use examples compare it with virtual machines keep it under 300 words.
```

Use:

```text
Role:
Software Engineer

Task:
Explain Docker.

Audience:
Beginners

Requirements:
- Under 300 words
- Compare with Virtual Machines
- Include one analogy
```

Much easier to understand.

---

# 6. Prompt Templates

Templates save time and improve consistency.

### Example Template

```text
Role:
...

Task:
...

Context:
...

Requirements:
...

Output Format:
...
```

Instead of writing prompts from scratch every time, fill in the blanks.

---

# Choosing the Right Structure

| Structure | Best Use |
|------------|----------|
| Markdown | Learning, writing, coding |
| XML | Complex prompts |
| JSON | APIs & structured outputs |
| Delimiters | Separating instructions from data |
| Templates | Reusable prompts |

---

# Before vs After

### ❌ Before

```text
Write an email to my manager saying I'll be late tomorrow.
```

### ✅ After

```markdown
# Role

Professional communication assistant

# Task

Write an email informing my manager that I'll be late tomorrow.

# Tone

Polite and professional

# Length

Under 120 words
```

Cleaner prompt.

More predictable output.

---

# Pro Tip

Don't overcomplicate your prompts.

For most tasks, **Markdown + clear headings** are all you need.

Use XML or JSON only when the task naturally benefits from extra structure.

---

# Key Takeaways

- Structure improves readability and consistency.
- Markdown is the best default choice.
- XML is useful for separating complex instructions.
- JSON is ideal for structured data.
- Delimiters prevent ambiguity.
- Templates make prompts reusable.

---
