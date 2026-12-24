# Sample session

An illustration of what studying with `syntax-study` is like. It was written by hand rather than recorded, and the learner is made up: a student who knows basic Python. The code is real. Most of it is from Anthropic's `skill-creator`, about 2,700 lines of Python plus docs, and the last section uses Python's built-in web server.

---

## Map

> **Learner:** explain this repo, I don't know where to start

**What it does:** it helps you write a skill for Claude, test whether the skill works, and package it into one file you can share.

| Part | Its job | Works with |
|---|---|---|
| `SKILL.md` | The instructions Claude follows. This is the real "main program" | Tells Claude when to run everything below |
| `scripts/run_loop.py` | Repeatedly tests and rewrites a skill's description | `run_eval.py`, `improve_description.py`, `generate_report.py` |
| `scripts/aggregate_benchmark.py` | Turns many test scores into averages | Reads `grading.json` files |
| `eval-viewer/` | Shows test results in your browser | Reads the test output folders |
| `scripts/package_skill.py` | Checks a skill, then zips it | `quick_validate.py` |
| `agents/` | Instructions for helper AIs that grade and compare results | Used from `SKILL.md` |

**How it connects:** you may be looking for a `main.py` that starts everything. There isn't one. Claude reads `SKILL.md` and runs the scripts as needed, so the scripts are more like separate tools in a toolbox than one app.

**Tools it uses:** PyYAML reads the settings at the top of `SKILL.md`. `claude -p` runs Claude from inside a script, with no chat window. Almost everything else comes with Python.

**Start reading here:**
1. `SKILL.md`, the first 30 lines, for the overall process
2. `scripts/package_skill.py`, which is short and does one complete job
3. `scripts/run_loop.py`, the most interesting logic

I read the scripts for packaging and the improvement loop. For the viewer and the `agents/` folder, I only looked at the outline.

**Try this:** if you deleted `quick_validate.py`, which row of the table would stop working?

**Next:** zoom into `scripts/run_loop.py`.

---

## Zoom

> **Learner:** ok what does scripts/run_loop.py do

**Its job:** find a description that makes Claude use a skill at the right times.

**Where it fits:** you run it from the terminal. It takes a list of test questions and a skill folder, and gives back the best description it found.

**How it works:**
1. Split the questions into a **train** group and a **test** group (line 69).
2. Try the current description on all of them (line 89).
3. Stop if every train question passes, or if it's out of attempts (lines 177 and 183).
4. Otherwise ask Claude for a better description (line 199) and go again.
5. At the end, pick the winner:

```python
best = max(history, key=lambda h: h["test_passed"] or 0)   # line 218
```

`max` with a `key` works like `sorted` with a `key`: it compares attempts by their test score.

**What would break without it:** you could still test a description by hand with `run_eval.py`, but you'd have to do every rewrite and retry yourself.

**The hard part: why split the questions?** Think of practice questions and a final exam. If you're graded on the same questions you practised, a high score might only mean you memorised them. So the description is improved using train results and judged on test results. Line 195 even removes the test scores before asking for a rewrite, so they can't influence it. The term for memorising instead of learning is **overfitting**.

**Try this:** the last attempt isn't always the one that gets picked. Why not?

**Next:** trace what happens when you package a skill.

---

## Trace

> **Learner:** what actually happens when I package a skill?

**Example:** packaging a folder called `syntax-study` that contains only `SKILL.md`.

| Step | Where | What happens | The data now |
|---|---|---|---|
| 1 | `package_skill.py:119` | Reads what you typed | `"syntax-study"`, plain text |
| 2 | `package_skill.py:53` | Turns it into a full path | `Path(".../syntax-study")` |
| 3 | `package_skill.py:72` | Hands it to the validator | the same path |
| 4 | `quick_validate.py:69` | Cuts out the header between the `---` lines | `"name: syntax-study\ndescription: ..."` |
| 5 | `quick_validate.py:77` | Turns that text into a dictionary | `{"name": "syntax-study", "description": "..."}` |
| 6 | `quick_validate.py:136` | All checks passed | `(True, "Skill is valid!")` |
| 7 | `package_skill.py:97` | Asks whether to skip each file | `False`, so keep it |
| 8 | `package_skill.py:100` | Adds the file to a zip | `syntax-study.skill` |

**In one line:** typed text → path → header text → dictionary → "valid" → zip file.

**Where it could go differently:** with no `SKILL.md`, line 66 catches it, the function returns `None`, and no zip is made.

**The help text is wrong here.** It says to run `python utils/package_skill.py`, but there's no `utils` folder. Running `python scripts/package_skill.py` fails too, because line 17 imports from `scripts`, which Python only finds if you start from the project folder with `python -m scripts.package_skill`. You'll meet this kind of outdated instruction a lot.

**Try this:** a `.skill` file is really a zip. How could you prove that yourself?

---

## Check

> **Learner:** quiz me on that

A skill has two folders of notes: `evals/` at the top, and `docs/evals/` further down. Which files end up in the package? Look at `should_exclude` in `package_skill.py`.

> **Learner:** neither, cuz evals is in the exclude list

You're right that `evals` is on an exclude list, but one of those folders does get packaged. There are two lists of folder names, and they're checked differently. Compare line 30 with line 34. What is `parts[1]` for each folder?

> **Learner:** ohh parts[1] is docs for the second one. so docs/evals stays in

Yes. Line 34 only looks at the first level inside the skill, so `docs/evals/` is kept. Line 30 checks every level, which is why `__pycache__` is skipped wherever it is.

Next one: what would you change to skip `evals` at every level?

---

## What gets saved in `.study/progress.md`

```markdown
# Study progress: skill-creator

Goal: understand how the project fits together
Explain it like: knows basic Python, casual tone

## Covered
- whole project: Map, 2026-12-24
- scripts/run_loop.py: Zoom, 2026-12-24
- packaging a skill: Trace, 2026-12-24

## Can explain
- how folders are skipped when packaging: worked out why docs/evals is kept, after one hint

## Revisit
- why run_loop splits train and test: read about it, not checked yet

## Terms
- **overfitting**: doing well on practice questions by memorising them
```

---

## The same code at two levels

The code is from Python's built-in web server, `http/server.py`, lines 455–462. It runs each time a browser asks for something.

```python
mname = 'do_' + self.command
if not hasattr(self, mname):
    self.send_error(
        HTTPStatus.NOT_IMPLEMENTED,
        "Unsupported method (%r)" % self.command)
    return
method = getattr(self, mname)
method()
```

### Baby

> **Learner:** baby mode, what does this bit do

Think of a front desk where every visitor hands over a slip with one word on it, and the receptionist finds the person who handles that word.

**Step 1: make a name** (line 455)

> **Exactly:** `self.command` holds the HTTP method as a string, such as `"GET"`. The `+` joins it onto `'do_'`, and the result, `"do_GET"`, is stored in the variable `mname`.
>
> **In plain words:** the slip says "GET". The receptionist writes "do_" in front of it, which gives the job title to look for: "do_GET".

**Step 2: check that someone has that job** (line 456)

> **Exactly:** `hasattr(self, mname)` returns `True` if this object has an attribute with that name. `self` is the object handling this request. `not` flips the result, so the indented lines run only when there's no match.
>
> **In plain words:** the receptionist checks the staff list. The next step only happens if nobody has that job title.

**Step 3: if nobody does, say so and stop** (lines 457–460)

> **Exactly:** `send_error` sends a response with status 501, Not Implemented. `%r` is replaced by the method name, with quotes around it. `return` ends the function, so the lines below never run.
>
> **In plain words:** "Sorry, nobody here does that." The visitor leaves, and the receptionist is finished with them.

**Step 4: if someone does, fetch them** (line 461)

> **Exactly:** `getattr(self, mname)` looks up the attribute named by the string and returns it. Here that's the `do_GET` method. It's stored in `method`, but hasn't run yet.
>
> **In plain words:** the receptionist finds the right person and brings them to the desk. They haven't started working yet.

**Step 5: get them to do the job** (line 462)

> **Exactly:** the parentheses in `method()` call the method, so `do_GET` runs now.
>
> **In plain words:** "Go ahead." Now the work happens.

**Try this one:** a visitor's slip says "DANCE". Which steps happen, and which don't?

### Senior

> **Learner:** senior mode, same bit

Dynamic dispatch by naming convention: the HTTP verb becomes a method name, looked up with `getattr` (`http/server.py:455-462`). Subclasses add a verb by defining `do_POST`, with nothing to register.

**What to notice**
- **The `do_` prefix is the safety boundary.** `self.command` comes straight from the client. Without the prefix, a request could name any attribute on the handler.
- **It's case-sensitive.** `get` looks for `do_get`, finds nothing and returns 501.
- **It's hard to trace.** Searching for callers of `do_GET` finds nothing, and a typo like `do_Post` only shows up as a 501 at runtime.

**Same logic elsewhere**
- **Django's class-based views.** You'd meet this when a view has `get()` but no `post()`. `View.dispatch` also uses `getattr` on the verb. **The difference:** Django checks the verb against an explicit list, `http_method_names`, instead of relying on a prefix, and it answers 405 rather than 501.
- **Webhook handlers.** You'd meet this when a payment provider sends an event type you don't handle. Many codebases use `handlers[event.type]`, which is the same lookup with an explicit table. **The difference:** an unknown event should usually get a 2xx, because an error makes many providers retry it.

**Try this one:** you want to add per-verb rate limiting without editing every `do_*` method. Where would you put it, and what does this design make awkward?
