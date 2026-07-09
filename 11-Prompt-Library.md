# Module 10: AI Agent Prompting

> "An AI assistant answers questions. An AI agent completes tasks."

---

# 🎯 Learning Objectives

By the end of this module, you'll understand:

- What an AI Agent is
- Agent Planning
- Memory
- Tool Selection
- Reflection Loops
- Multi-Agent Collaboration
- MCP (Model Context Protocol)
- Autonomous Workflows

---

# What is an AI Agent?

An AI agent is an AI system that can:

- Plan tasks
- Use tools
- Remember information
- Make decisions
- Complete multi-step workflows

Unlike a chatbot, an agent focuses on achieving a goal, not just answering a question.

---

# 1. Agent Planning

Before taking action, an agent creates a plan.

### Example

User asks:

```text
Plan a 5-day trip to Japan.
```

Possible plan:

```text
1. Decide cities.
2. Estimate budget.
3. Suggest hotels.
4. Recommend attractions.
5. Build itinerary.
```

Breaking the task into steps leads to better results.

---

# 2. Memory

Memory helps agents remember information across tasks.

### Example

User says:

```text
I'm a vegetarian.
```

Later:

```text
Recommend restaurants in Tokyo.
```

The agent remembers the preference and suggests vegetarian-friendly options.

Without memory, the user would need to repeat the preference every time.

---

# 3. Tool Selection

Agents often have access to multiple tools.

Examples:

- Web Search
- Database
- Calculator
- Python
- Email
- Calendar
- File Reader

The agent decides which tool is appropriate for the task.

### Example

```text
Question:
What's the weather tomorrow?

↓

Use Weather API

↓

Generate response
```

The AI doesn't guess—it retrieves real information.

---

# 4. Reflection Loops

After completing a task, the agent reviews its work.

Example:

```text
Generate report
      ↓
Review report
      ↓
Fix mistakes
      ↓
Return final version
```

Reflection improves accuracy and quality before presenting the final answer.

---

# 5. Multi-Agent Collaboration

Large problems can be divided among specialized agents.

### Example

```text
Research Agent
        ↓
Writing Agent
        ↓
Review Agent
        ↓
Final Report
```

Each agent has a specific responsibility, making the workflow more organized and scalable.

---

# 6. MCP (Model Context Protocol)

MCP is a standard that allows AI models to communicate with external tools and services in a consistent way.

Instead of building custom integrations for every application, MCP provides a common interface.

### Example

```text
User asks for sales insights.

↓

Agent connects to an MCP server.

↓

MCP fetches data.

↓

Agent analyzes results.

↓

Final response.
```

Think of MCP as a universal connector between AI and external systems.

---

# 7. Autonomous Workflows

An autonomous workflow is a sequence of actions performed with minimal user intervention.

### Example

```text
Receive task
      ↓
Plan
      ↓
Select tools
      ↓
Execute
      ↓
Review
      ↓
Deliver result
```

The user provides the goal, while the agent manages the process.

---

# AI Assistant vs AI Agent

| AI Assistant | AI Agent |
|--------------|----------|
| Answers questions | Completes tasks |
| Usually one response | Multi-step workflow |
| Limited tool usage | Uses multiple tools |
| Little or no memory | Can use memory |
| Reactive | Goal-oriented |

---

# Best Practices

✅ Give agents a clear objective.

✅ Break complex tasks into steps.

✅ Use tools instead of guessing.

✅ Store only useful memory.

✅ Review results before returning them.

---

# Common Mistakes

❌ Giving vague goals.

❌ Allowing unnecessary tool usage.

❌ Storing excessive memory.

❌ Skipping validation before returning results.

❌ Making one agent responsible for everything.

---

# Pro Tip

An agent doesn't need to be fully autonomous.

Many production systems use **human-in-the-loop** workflows, where the agent asks for approval before taking important actions like sending emails, making purchases, or deleting data.

---

# Key Takeaways

- AI agents focus on completing goals, not just answering questions.
- Planning improves task execution.
- Memory enables personalized experiences.
- Tools connect agents to real-world data and services.
- Reflection improves reliability.
- Multi-agent systems divide complex work.
- MCP standardizes communication between AI and external tools.

---

# Mini Exercise

Design an AI agent that helps students prepare for exams.

Your workflow should include:

- Planning
- Memory
- Tool selection
- Reflection
- Final response

Draw the workflow before implementing it.

---

# Quick Quiz

1. What is the main difference between an AI assistant and an AI agent?

2. Why is planning important for agents?

3. What role does memory play?

4. Why should agents use tools instead of guessing?

5. What problem does MCP solve?

---

# 🎉 Congratulations!

You have completed the core Prompt Engineering course.

From here, you're ready to build production-ready prompts, AI assistants, and AI agents.