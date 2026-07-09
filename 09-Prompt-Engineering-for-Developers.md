# Module 9: Prompt Engineering for Developers

> "Production AI isn't one prompt—it's a workflow."

---

# 🎯 Learning Objectives

By the end of this module, you'll understand:

- Prompt Chaining
- Multi-Step Workflows
- Function Calling
- Tool Use
- Structured Outputs
- JSON Generation
- Error Handling
- Prompt Versioning

---

# 1. Prompt Chaining

Instead of asking the AI to do everything at once, split the task into smaller prompts.

### ❌ Single Prompt

```text
Read this research paper, summarize it, generate interview questions, and create flashcards.
```

---

### ✅ Prompt Chain

```text
Step 1:
Summarize the paper.

↓

Step 2:
Generate interview questions from the summary.

↓

Step 3:
Create flashcards from the questions.
```

Smaller prompts are easier to debug and produce more reliable results.

---

# 2. Multi-Step Workflows

Many AI applications follow a pipeline.

### Example

```text
User Question
      ↓
Understand Intent
      ↓
Retrieve Information
      ↓
Generate Response
      ↓
Review Output
```

Each stage has a clear responsibility.

---

# 3. Function Calling

Sometimes the AI shouldn't answer directly—it should call a function or API.

### Example

User asks:

```text
What's the weather in Mumbai?
```

Instead of guessing:

```text
Call:
get_weather(city="Mumbai")
```

The application runs the function and returns the real data.

Use function calling whenever real-time or external data is required.

---

# 4. Tool Use

Modern AI systems can use tools like:

- Web Search
- Database Queries
- Calculators
- Code Execution
- File Readers
- Email APIs

### Example Workflow

```text
User asks a question
      ↓
AI decides a tool is needed
      ↓
Tool executes
      ↓
Results returned to AI
      ↓
Final response
```

The AI orchestrates the process instead of inventing information.

---

# 5. Structured Outputs

Free-form text is great for humans.

Applications usually need structured data.

### Example

Instead of:

```text
The customer seems satisfied.
```

Return:

```json
{
  "sentiment": "Positive",
  "confidence": 0.97
}
```

Structured outputs are easier for software to process.

---

# 6. JSON Generation

When another application will consume the response, JSON is a common choice.

### Example Prompt

```text
Extract the following information.

Return ONLY valid JSON.

Fields:
- Name
- Email
- Skills
```

The application can parse the response directly.

---

# 7. Error Handling

AI won't always have enough information.

Design prompts that handle missing data gracefully.

### Instead of

```text
Answer every question.
```

Use

```text
If information is missing:

- Say what is missing.
- Do not guess.
- Ask for clarification if needed.
```

Reliable systems fail safely.

---

# 8. Prompt Versioning

Prompts evolve over time.

Keep track of changes just like source code.

### Example

```text
v1.0
Basic summarization

↓

v1.1
Added bullet points

↓

v1.2
Added citations

↓

v2.0
Improved formatting and reliability
```

Versioning makes it easy to compare improvements and roll back if needed.

---

# Example Workflow

Imagine building an AI Resume Reviewer.

```text
Upload Resume
      ↓
Extract Text
      ↓
Identify Skills
      ↓
Compare with Job Description
      ↓
Generate Suggestions
      ↓
Return Structured Report
```

Instead of one huge prompt, each step solves a specific problem.

---

# Best Practices

✅ Break large tasks into smaller steps.

✅ Use tools when external data is needed.

✅ Prefer structured outputs for applications.

✅ Handle errors gracefully.

✅ Version important prompts.

---

# Common Mistakes

❌ One giant prompt for everything.

❌ Asking the AI to guess missing information.

❌ Returning unstructured text when JSON is needed.

❌ Forgetting to test prompt changes after updates.

---

# Pro Tip

Treat prompts like code.

Review them.

Test them.

Version them.

Improve them.

The best AI engineers don't just write prompts—they maintain them.

---

# Key Takeaways

- Prompt chaining improves reliability.
- Multi-step workflows simplify complex tasks.
- Function calling connects AI to external systems.
- Tools provide real-world information.
- Structured outputs make AI easier to integrate.
- Prompt versioning helps manage changes over time.

---