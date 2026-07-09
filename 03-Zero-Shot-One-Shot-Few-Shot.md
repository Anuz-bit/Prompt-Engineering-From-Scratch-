# Module 3: Zero-Shot, One-Shot & Few-Shot Prompting

> "Sometimes telling is enough. Sometimes showing works better."

---

# 🎯 Learning Objectives

By the end of this module, you'll understand:

- What Zero-Shot Prompting is
- What One-Shot Prompting is
- What Few-Shot Prompting is
- When to use each approach
- Their advantages and limitations

---

# What is Zero-Shot Prompting?

In Zero-Shot Prompting, you simply ask the AI to perform a task **without providing any examples**.

The model relies entirely on its pre-trained knowledge.

### Example

```text
Translate the following sentence into French:

"Good morning."
```

The AI already knows how translation works, so no example is needed.

### Best For

- General questions
- Explanations
- Coding help
- Summaries
- Brainstorming

---

# What is One-Shot Prompting?

One-Shot Prompting means giving the AI **one example** before asking it to solve your task.

The example teaches the expected format or style.

### Example

```text
Example:

Input:
Apple

Output:
Fruit

Now classify:

Input:
Carrot

Output:
```

The AI learns the pattern from a single example.

### Best For

- Formatting
- Simple classification
- Writing style
- Consistent responses

---

# What is Few-Shot Prompting?

Few-Shot Prompting means providing **multiple examples** so the AI can better understand the desired pattern.

### Example

```text
Input: Apple
Output: Fruit

Input: Carrot
Output: Vegetable

Input: Mango
Output:
```

The AI now has a much stronger understanding of the task.

### Best For

- Complex classifications
- Custom formats
- Pattern recognition
- Consistent outputs

---

# Real-World Analogy

Imagine teaching someone to solve math problems.

### Zero-Shot

"Find the answer."

They use whatever they already know.

### One-Shot

Show them **one solved problem**.

Now they understand the method.

### Few-Shot

Show them **three or four solved problems**.

Now they're much more likely to solve new problems correctly.

The same idea applies to LLMs.

---

# Comparison

| Technique | Examples Given | Best For |
|-----------|----------------|----------|
| Zero-Shot | 0 | General tasks |
| One-Shot | 1 | Teaching a format |
| Few-Shot | 2+ | Pattern-based tasks |

---

# Example: Sentiment Classification

## ❌ Zero-Shot

```text
Classify the sentiment:

"I love this movie."
```

Works well, but the output format may vary.

---

## ✅ One-Shot

```text
Example:

Text:
"This phone is terrible."

Sentiment:
Negative

Now classify:

Text:
"I love this movie."

Sentiment:
```

The AI follows the demonstrated format.

---

## ✅ Few-Shot

```text
Text:
"This phone is terrible."

Sentiment:
Negative

Text:
"The food was amazing."

Sentiment:
Positive

Text:
"It was okay."

Sentiment:
Neutral

Now classify:

Text:
"I love this movie."

Sentiment:
```

The AI now understands both the categories and the expected output style.

---

# Which One Should You Use?

Use **Zero-Shot** when:

- The task is simple
- The model already understands it well
- You want a quick response

Use **One-Shot** when:

- You need a specific format
- One example is enough to demonstrate the pattern

Use **Few-Shot** when:

- The task is more complex
- Consistency matters
- You want the AI to imitate a specific style or structure

---

# Advantages & Limitations

### Zero-Shot

✅ Fast and simple

❌ Less control over formatting and style

---

### One-Shot

✅ Easy to guide the model

❌ One example may not cover all cases

---

### Few-Shot

✅ Most consistent outputs

✅ Better for complex tasks

❌ Longer prompts consume more tokens

---

# Pro Tip

Start with **Zero-Shot**.

If the output isn't what you want, add **one example**.

If it's still inconsistent, move to **Few-Shot**.

Don't jump straight to a long prompt unless it's necessary.

---

# Key Takeaways

- Zero-Shot uses no examples.
- One-Shot uses one example.
- Few-Shot uses multiple examples.
- More examples generally improve consistency.
- More examples also increase prompt length and token usage.

---
