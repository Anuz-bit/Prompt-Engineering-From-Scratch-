# Module 1: Introduction to Prompt Engineering

> "The quality of an AI's response depends largely on the quality of your prompt."

---

## 🎯 Learning Objectives

By the end of this module, you'll understand:

- What Prompt Engineering is
- Why prompts matter
- How LLMs interpret prompts
- Tokens vs Words
- Context Window
- Temperature
- Hallucinations
- Why the same prompt can produce different answers

---

# What is Prompt Engineering?

Prompt Engineering is the process of writing clear and effective instructions that help an AI model generate better responses.

Think of an AI as a highly knowledgeable assistant—it can do incredible things, but it can't read your mind. The clearer your instructions, the better the results.

### 💡 Analogy

Imagine asking a chef:

❌ "Cook something."

You'll get *something*, but maybe not what you wanted.

Now try:

✅ "Make a spicy vegetarian pasta for two in under 30 minutes."

The chef now knows exactly what success looks like.

Prompting works the same way.

---

# Why Prompts Matter

A vague prompt forces the AI to guess your intent.

A detailed prompt removes ambiguity and leads to more accurate, useful, and consistent responses.

### ❌ Bad Prompt

```text
Explain Python.
```

### ✅ Better Prompt

```text
Explain Python programming to a beginner who already knows C++.

Cover:
- Syntax differences
- Variables
- Functions

Use simple examples.
Keep it under 300 words.
```

### Why It Works

The improved prompt specifies:

- Audience
- Goal
- Scope
- Output length
- Style

The AI spends less effort guessing and more effort solving your actual problem.

---

# How LLMs Interpret Prompts

Large Language Models don't "think" like humans.

They generate text **one token at a time**, always predicting the most likely next token based on everything they've seen so far.

```text
Prompt
   ↓
Tokenizer
   ↓
Tokens
   ↓
Model predicts next token
   ↓
Repeat until complete
```

Every new token becomes part of the context for the next prediction.

---

# Tokens vs Words

A **word** is what humans read.

A **token** is the chunk of text the model processes.

For example:

```text
Artificial Intelligence
```

might be split into multiple tokens.

This matters because AI models have token limits—not word limits.

---

# Context Window

The **context window** is the maximum amount of information a model can consider in one conversation.

It includes:

- Your prompt
- Previous messages
- Uploaded content
- The model's response

If the conversation becomes too long, older information may no longer fit in the context.

---

# Temperature

Temperature controls how random or creative the model's responses are.

| Low Temperature | High Temperature |
|-----------------|------------------|
| Predictable | Creative |
| Consistent | More varied |
| Great for code | Great for brainstorming |

Use **low temperature** for tasks where accuracy and consistency matter.

Use **high temperature** when you want diverse ideas.

---

# Hallucinations

A hallucination happens when the AI confidently generates information that is incorrect or made up.

### Example

Question:

> Who won the Nobel Prize in Computer Science?

There is **no Nobel Prize in Computer Science**, but a model might invent an answer instead of correcting the premise.

Always verify important facts, especially in technical, legal, medical, or financial work.

---

# Why the Same Prompt Gives Different Answers

Even with the same prompt, outputs can vary because of:

- Temperature settings
- Random sampling
- Conversation history
- Model updates
- Different AI models

This is normal behavior.

---

# Key Takeaways

- Prompt Engineering is about writing better instructions.
- Clear prompts reduce ambiguity.
- LLMs generate responses one token at a time.
- Tokens are different from words.
- Every model has a limited context window.
- Temperature affects creativity and consistency.
- AI can hallucinate, so verify important information.

---
