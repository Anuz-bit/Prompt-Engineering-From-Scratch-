# Module 2: Anatomy of a Good Prompt

> "A good prompt isn't longer—it’s clearer."

---

# 🎯 Learning Objectives

By the end of this module, you'll know how to structure prompts using:

- Role
- Goal
- Context
- Constraints
- Input
- Output Format
- Tone
- Examples
- Success Criteria

Think of these as LEGO blocks—you don't always need every block, but the more relevant blocks you use, the better your prompt becomes.

---

# The Prompt Formula

```text
Role
  ↓
Goal
  ↓
Context
  ↓
Input
  ↓
Constraints
  ↓
Output Format
  ↓
Tone
  ↓
Examples (Optional)
  ↓
Success Criteria
```

---

# 1. Role

The **Role** tells the AI who it should act as.

Giving the model a role helps it choose the right vocabulary, reasoning style, and perspective.

### ❌ Bad Prompt

```text
Explain Kubernetes.
```

### ✅ Better Prompt

```text
You are a DevOps engineer.

Explain Kubernetes to a backend developer who has never used it.
```

**Why it works:** The AI now answers from a DevOps perspective instead of giving a generic explanation.

---

# 2. Goal

The **Goal** defines exactly what you want.

Without a goal, the AI has to guess.

### ❌ Bad Prompt

```text
Write about AI.
```

### ✅ Better Prompt

```text
Explain how AI is used in healthcare for college students.
```

**Why it works:** A specific goal produces a focused answer.

---

# 3. Context

Context gives the AI background information.

The more relevant context you provide, the less the AI has to assume.

### ❌ Bad Prompt

```text
Improve my resume.
```

### ✅ Better Prompt

```text
I'm a final-year Computer Science student applying for AI internships.

Improve my resume to highlight technical projects and internship experience.
```

**Why it works:** The AI knows who you are and what you're aiming for.

---

# 4. Input

Clearly provide the information the AI should work with.

### ❌ Bad Prompt

```text
Summarize this.
```

### ✅ Better Prompt

```text
Summarize the following article in five bullet points:

<article>
...
</article>
```

**Why it works:** The AI knows exactly what content to process.

---

# 5. Constraints

Constraints define the boundaries of the response.

They answer questions like:

- How long?
- Which language?
- What to include?
- What to avoid?

### ❌ Bad Prompt

```text
Write a LinkedIn post.
```

### ✅ Better Prompt

```text
Write a LinkedIn post under 200 words.

Use a professional tone.

End with a question to encourage engagement.
```

**Why it works:** Constraints make the output more predictable and usable.

---

# 6. Output Format

Tell the AI how you want the answer presented.

### ❌ Bad Prompt

```text
Compare Python and Java.
```

### ✅ Better Prompt

```text
Compare Python and Java using a table with these columns:

- Feature
- Python
- Java
```

**Why it works:** Structured outputs are easier to read and reuse.

---

# 7. Tone

Tone changes *how* the response sounds.

Examples:

- Professional
- Friendly
- Casual
- Technical
- Persuasive
- Formal

### Example

Instead of saying:

```text
Write an email.
```

Try:

```text
Write a polite and professional email.
```

---

# 8. Examples (Few-Shot Prompting)

Sometimes the best way to explain your expectations is by showing one.

### Example

```text
Question:
2 + 2

Answer:
4

Question:
5 + 3

Answer:
```

The AI immediately understands the expected format.

Examples are especially useful for classification, formatting, and style matching.

---

# 9. Success Criteria

Tell the AI what a successful answer looks like.

### Example

```text
Your response should:

- Be beginner-friendly
- Include one analogy
- Stay under 300 words
- End with a short summary
```

The AI now has a checklist to follow.

---

# Putting It All Together

Instead of writing:

```text
Teach me SQL.
```

Write:

```text
You are an experienced database instructor.

Teach SQL to a beginner who already knows Python.

Focus on SELECT, WHERE, and JOIN.

Use simple examples.

Keep the explanation under 500 words.

End with three practice questions.
```

Notice how every building block works together to produce a clearer prompt.

---

# Prompt Checklist

Before sending a prompt, ask yourself:

- ✅ Did I assign a role?
- ✅ Is my goal clear?
- ✅ Did I provide enough context?
- ✅ Did I include the necessary input?
- ✅ Did I set useful constraints?
- ✅ Did I specify the output format?
- ✅ Did I define the desired tone?
- ✅ Would an example help?
- ✅ Did I explain what success looks like?

If most of these are answered, you're likely to get a high-quality response.

---

# Key Takeaways

- A good prompt is clear, not complicated.
- Role helps the AI adopt the right perspective.
- Goal keeps the response focused.
- Context reduces guessing.
- Constraints improve consistency.
- Output format makes responses easier to use.
- Examples teach expectations.
- Success criteria define what "good" means.

---