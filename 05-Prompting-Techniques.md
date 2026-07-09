# Module 5: Prompting Techniques

> "Different problems need different prompting strategies."

---

# 🎯 Learning Objectives

By the end of this module, you'll understand:

- Chain of Thought
- Step-by-Step Prompting
- Self-Consistency
- ReAct
- Reflection Prompting
- Critique Prompting
- Debate Prompting
- Tree of Thoughts

---

# 1. Step-by-Step Prompting

Break a complex problem into smaller steps.

### ❌ Bad Prompt

```text
Solve this complex math problem.
```

### ✅ Better Prompt

```text
Solve the problem step by step.

Show each calculation clearly before giving the final answer.
```

### Best For

- Math
- Algorithms
- Logical reasoning
- Tutorials

---

# 2. Chain of Thought (CoT)

Chain of Thought encourages the model to reason through a problem before answering.

### Example

```text
Solve the problem carefully before giving the final answer.
```

### Best For

- Complex reasoning
- Multi-step problems
- Planning

### ⚠️ Modern Best Practice

Older guides often recommend prompts like:

```text
Let's think step by step.
```

Modern AI models already perform internal reasoning. Instead of asking for hidden reasoning, ask for:

- A concise explanation
- Key steps
- Final reasoning summary

This keeps responses clearer and aligns with current best practices.

---

# 3. Self-Consistency

Instead of relying on a single reasoning path, encourage the model to consider multiple possibilities before choosing the most consistent answer.

### Example

```text
Consider different possible approaches to solve this problem.

Choose the most reliable solution and explain why.
```

### Best For

- Logical puzzles
- Complex decisions
- Mathematical reasoning

---

# 4. ReAct (Reason + Act)

ReAct combines reasoning with actions such as using tools, searching for information, or performing calculations.

### Example

```text
Analyze the problem.

If additional information is needed, identify what should be searched before answering.
```

### Best For

- AI Agents
- Tool calling
- Web search
- Database queries

---

# 5. Reflection Prompting

Reflection asks the model to review its own answer before finishing.

### Example

```text
Answer the question.

Then review your answer for mistakes or missing information before presenting the final version.
```

### Best For

- Reports
- Code generation
- Essays
- Technical writing

---

# 6. Critique Prompting

Instead of immediately improving something, first analyze what's wrong.

### Example

```text
Review the following resume.

Identify weaknesses first.

Then provide an improved version.
```

### Best For

- Resume reviews
- Writing
- Code reviews
- Design feedback

---

# 7. Debate Prompting

Ask the model to evaluate multiple viewpoints before reaching a conclusion.

### Example

```text
Discuss the advantages and disadvantages of remote work.

Present both perspectives before giving a balanced conclusion.
```

### Best For

- Decision making
- Research
- Policy discussions
- Ethics

---

# 8. Tree of Thoughts (ToT)

Instead of following one solution path, Tree of Thoughts explores several possible paths before selecting the strongest one.

### Example

```text
Generate three possible solutions.

Evaluate each one.

Recommend the best option with a short justification.
```

### Best For

- Planning
- Strategy
- Brainstorming
- Product design

---

# Which Technique Should You Use?

| Technique | Best For |
|-----------|----------|
| Step-by-Step | Tutorials, math, coding |
| Chain of Thought | Complex reasoning |
| Self-Consistency | Better reliability |
| ReAct | AI agents & tools |
| Reflection | Reviewing answers |
| Critique | Finding weaknesses |
| Debate | Comparing viewpoints |
| Tree of Thoughts | Exploring multiple solutions |

---

# When NOT to Use

❌ Don't use Step-by-Step for simple factual questions.

❌ Don't use Reflection for every prompt—it increases response time.

❌ Don't use Tree of Thoughts for basic tasks like translations.

❌ Don't use Debate when only one factual answer exists.

❌ Don't use ReAct if no external tools or information are needed.

---

# Pro Tip

Start simple.

Only introduce advanced techniques when the task actually benefits from them.

For many everyday tasks, a clear prompt with good context is enough.

---

# Key Takeaways

- Different prompting techniques solve different kinds of problems.
- Step-by-Step makes complex tasks easier to follow.
- Chain of Thought supports reasoning, but modern models already reason internally.
- Reflection and Critique improve quality.
- ReAct powers AI agents.
- Tree of Thoughts explores multiple solutions before choosing one.

---
