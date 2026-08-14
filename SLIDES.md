# Prezentation slides

This documnt describes what I would like to put on the slides for my presentation.
---

# Page 1 - Intro

Introduce myself and the topic of my presentation.

Topic:

> What does the on-policy self-distillation technique
> mean for running local coding agents?

> by Maciej Zieliński, from OdraDev

---

# Page 2 - On-Policy Self-Distillation

What is on-policy self-distillation?

- **On-policy** - agent learns from its own outputs,
- **Distillation** - agent is asked to do the same task multiple times, and teacher model decides which outputs are the best to learn from,
- **Self** - the model is its own teacher.

---

# Page 3 - On-Policy Self-Distillation (2)

Paper: "Self-distillation enables continual learning."
https://arxiv.org/pdf/2601.19897

<!-- image -->
![image](sdft-vs-sft.png)

- SFT - Supervised Fine-Tuning
- SDFT - Self-Distillation Fine-Tuning

---

# Page 4 - Coding Agents Mistakes

Now I'll be talking about mistakes that coding agents make.

Most mistakes coding agents make are due to insufficient knowledge.

Knowledge comes from:
- internal knowledge learned from training data,
- context (or prompt),

---

# Page 5 - Insufficient Internal Knowledge

Knowledge of a model quickly becomes unsufficient:
- as new versions of packages get released,
- or when it blends knowledge from multiple versions of the same package,
- or when the task is about old versions of packages (maintaining legacy code),
- or when it makes assumptions about the environment (bash on Linux vs MacOS).

Real example:

Title: "TypeScript 7 removes the baseUrl compiler option entirely (TS5102), breaking tsconfig.json files that combine baseUrl with paths"

`TypeScript 7 removes the baseUrl compiler option entirely`

Running tsc -p tsconfig.json --noEmit fails immediately with:

```text
tsconfig.json(18,5): error TS5102: Option 'baseUrl' has been removed. Please remove it from your configuration.
  Use '"paths": {"*": ["./*"]}' instead.
```

---

# Page 6 - Insufficient Context

Knowledge can also come from the context, but can be misleading.

## Example of insufficient context

Consider this code snippet:
```python
# calc.py
def add(a, b):
    return a + b

def multiply(a, b):
    return a * b
```

Consider this prompt:
```markdown
## Knowledge
Use `calc.py` to do arithmetic operations.
Available methods:
- add(a: int, b: int) -> int

## Task
Print the result of multiplying 3 and 4.
```

Then the coding agent will generate:
```python
from calc import add

result = 0
for i in range(3):
    result = add(result, 4)
print(result)
```

But we all know that the correct code is:
```python
from calc import multiply

print(multiply(3, 4))
```

This example is trivial, but with 100k of efficient context window,
it happens all the time on large codebases.

# Page 7 - Knowledge Distillation from Coding Agents

We made an experiment:

Repeat:
1. Pick a few random Rust open-source libraries.
2. Create a coding task that uses all those libraries.
3. Run a coding agent to solve the task.
4. Note what went wrong and what was the mistake.

Verify:
1. Pick a few random Rust open-source libraries.
2. Check if the coding agent's solution is correct.
3. Run the coding agent without the distilled knowledge.
4. Run the coding agent with the distilled knowledge in the context.
5. Compare the results.

Results:
- Average token usage dropped by ~15%,
- Average tools call usage dropped by ~20%,
- Increased stability: Solving the same task multiple times shows smaller variance in the amount of used tokens.

# Page 8 - From Context to Weights

We can distill as much knowledge as we want.

Deciding what to put back into the model's weights is the key question!

One possible future is having specialized models for each repository, that is
run on the developer's machine, and is continuously distilled from the
developer's coding activity and shared with other developers working on the same
repository.

# Page 9 - It's already happening

Combining all the above with running LLM locally, we can use on-policy
self-distillation to improve coding agents' performance.

![movie](continualcode.mp4)

# Page 10 - Thanks

Thanks! Happy distilling!
Q&A

Maciej Zieliński <maciej@odra.dev>