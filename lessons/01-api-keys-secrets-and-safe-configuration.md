# Lesson 1: API keys, secrets and safe configuration

> Module 3 - LLM APIs and Tool Calling | Unwrapping AI
> Beginner promise: no prior clue is assumed. Read slowly, type the code, break it, fix it.
> Everything runs offline with a mock model. No API key, no network, no cost.

## 1. A story first

A learner pushes a project to GitHub with a real API key inside the code. Within hours, strangers use that key and the bill belongs to the learner. The code was good. The secret handling was not. This lesson makes that mistake impossible in your own projects.

## 2. The idea in plain English

An API key is a password for a program. Whoever holds it can spend your money and act as you. So a key never lives in code, never in a screenshot, never in a chat message, and never in a Git commit. It lives in an environment variable on your machine, or in a secret manager in production.

Configuration is everything that changes between your laptop and production: keys, model names, limits. Code stays the same; configuration changes. Separating the two is what lets the same program run safely in both places.

In this module you need no real key at all. The mock model runs offline. You will still learn the safe shape now, so the habit exists before money is involved. If a key ever leaks, rotate it immediately: create a new one, deploy it, then delete the old one. Deleting first breaks your app; rotating in that order does not.

| Piece | Meaning | Why it matters |
|---|---|---|
| In code | Never | Anyone who reads the repo owns the key |
| Environment variable | Local development | Not committed, easy to change |
| Secret manager | Production | Access control, audit, rotation |
| In logs | Never | Logs get copied everywhere |

## 3. Real-world case

A small support tool printed its full configuration at startup to help debugging, including the key. The log file was shared in a bug report. The fix was not better debugging; it was redaction: log only that a key exists, never its value. Our `safe_config_summary()` does exactly that.

## 4. Build along

Type this yourself. Do not copy-paste the first time; typing builds memory.
Run it from the module root with `PYTHONPATH=src python3 your_file.py`,
or explore interactively the same way.

```python
import os

# Read from the environment. Never hard-code a key.
api_key = os.environ.get('LLM_API_KEY')
print('configured' if api_key else 'mock mode: no key needed')
# In this module: from course03.config import safe_config_summary
# print(safe_config_summary())  -> {'api_key': '<redacted>', 'mode': 'mock'}
```

Run it. Then change one value and predict the result before running again.
Prediction is where learning happens. If the result surprises you, that
surprise is the lesson: write down what you expected and what happened.

## 5. How professionals use this

- The model proposes; your code decides. Keep that boundary sharp.
- Validate at the boundary, log every call, and measure cost per request.
- Prefer small, single-purpose tools with strict schemas.
- Test with mocks on every change; evaluate with a real model before release.
- Record what you measured. A claim without a number is only an opinion.

## 6. Common beginner mistakes

- Pasting a key into code 'just for testing', then committing it
- Printing the key in a startup log or error message
- Sharing one key across every project, so one leak breaks everything
- Forgetting `.env` and key files in `.gitignore`

## 7. Mini exercise (15 minutes)

Run `safe_config_summary()` with no key set, then with a fake value in the environment. Confirm the value never appears in the output. Then check this repo's `.gitignore` and name three things it protects.

Write a three-line note afterwards: what broke, why it broke, and what fixed
it. Keep these notes; they become your interview stories.

## 8. Interview angle

**Question:** Where should an API key live, and what do you do if one leaks?

**Strong answer:** Environment variable locally, secret manager in production, never in code or logs. If it leaks: create a new key, deploy it, delete the old one, then check usage logs for abuse. Mention redaction in logs; interviewers listen for it.

Interviewers reward clarity and evidence more than memorised definitions.
Start with the business problem, give the smallest example, state the
trade-off, and end with how you would test it.

## 9. Checkpoint

- [ ] I can explain the idea without reading.
- [ ] I typed and ran the code.
- [ ] I broke it once and fixed it.
- [ ] I can name one real system that needs this.
- [ ] I can answer the interview question aloud in under a minute.

Next lesson builds on this one. Small daily progress beats one heroic weekend.

## 10. Deep dive: think like a builder

Every tool-calling system can be read as four questions. What does the model
propose? What does my code check before anything executes? What happens when
the call fails, times out, or repeats? What did it cost, and where is that
recorded? Write those four answers before coding. Beginners start with the
prompt; builders start with the contract and the guards.

Use this debugging ladder when stuck: read the last line of the error first,
print the smallest failing input, check the tool name and arguments the model
proposed, check which guard rejected them, then change one thing at a time.
Random changes create new bugs and destroy evidence.

| Habit | Weak version | Strong version |
|---|---|---|
| Trust | "The model said so" | Validated tool result |
| Errors | "It failed" | Typed error, calm user message, private log |
| Cost | "Probably cheap" | Tokens and cost per request, measured |
| Safety | "The prompt forbids it" | Allow-list, approval, limits in code |

## 11. Teach it back

Explain this lesson aloud in two minutes as if teaching a younger student.
Use the story, one code example, and one warning. If you cannot teach it
simply, you have found the exact gap to revise. Teaching is not the reward
after learning; teaching is the method of learning.
