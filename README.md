# day5.md
# Day 5 — Context Engineering

## What I Learned Today
Context Engineering is the practice of giving AI structured information
about *you* before asking it to do something. The more relevant context
you provide, the more useful and personalized the output becomes.

---

## The Experiment

I ran the same prompt twice — once without context, once with.

### Prompt A (No Context)
> "Create a 30-day learning roadmap."

**Result:** A generic roadmap with placeholder projects, vague resources,
and no clear endpoint. Could apply to anyone. Useful to no one specifically.

### Prompt B (With Context)
> "Create a 30-day learning roadmap."
> Context: Professional | Skills: Excel + basic Python | Goal: Data Analyst
> job | Time: 1.5 hrs/day | Level: Beginner-Intermediate | Style: Projects

**Result:** A step-by-step plan that skipped what I already knew, used
real datasets (Titanic, Kaggle), named exact tools (Pandas, Tableau, SQL),
and ended with 3 portfolio projects + 3 job applications.

---

## Side-by-Side Comparison

| Dimension        | Prompt A (No Context)       | Prompt B (With Context)          |
|------------------|-----------------------------|----------------------------------|
| Starting point   | Day 1 = absolute zero       | Skips what you already know      |
| Resources        | Generic platforms            | Matched to your learning style   |
| Projects         | Placeholder descriptions     | Real datasets, job-relevant      |
| End state        | "Portfolio-ready" — vaguely | 3 projects + 3 job applications  |
| Would you follow?| Probably not                 | Yes — every day has a clear task |

---

## Key Learnings

1. **Context is not optional — it's the prompt.** The instruction is just
   the action. Context is what makes it *yours*.

2. **Good context has 6 elements:**
   - Current situation (student / professional / freelancer)
   - Current skills (what you already know)
   - Goal (specific target outcome)
   - Available time (hours per day)
   - Experience level (beginner / intermediate)
   - Preferred learning style (videos / projects / reading)

3. **Context eliminates waste.** A generic roadmap has 30 days of steps.
   A contextualized one only has the steps *you* actually need.

---

## Screenshots
<img width="2880" height="3332" alt="context_engineering_linkedin_post" src="https://github.com/user-attachments/assets/89dc3569-45b8-4166-a1e3-9d3dee050307" />

---

## Resources
- [Anthropic Claude](https://claude.ai)
- [What is Context Engineering? — Tobi Lutke Tweet](https://x.com/tobi/status/1935533722754367656)

---

## Reflection
Before today I thought better prompts meant longer prompts.
Now I realize — longer *context* with a short prompt beats a long prompt
with no context every time.
