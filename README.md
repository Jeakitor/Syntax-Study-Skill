# Syntax Study

*A skill that turns your AI assistant into a code tutor, so you understand the project instead of only running it.*

AI makes it easy to build things you can't explain, like no joke. Syntax Study helps you catch up and understand: it breaks down a codebase, then checks that you followed it. When you get something wrong, it points you to the right lines and lets you try again before it gives you the answer.

This reply is from one of our tests. The student's answer was scripted, and the question was how an app knows who's logged in:

> **Student:** umm i think it sends my password again every time the page loads?
>
> **Syntax Study:** Not quite, your password isn't sent again on a refresh. [...] Here's a hint: every time the home page loads, `home()` calls `get_user()` first. Open `app.py:20-24` and have a look at those few lines.
>
> What is `get_user()` using to work out who you are, and where in `login()` did that get set?

Without the skill, the same assistant explained the full answer straight away!

## What it does

Ask in your own words. You don't need to remember the mode names.

| Mode | What you get | Try saying |
|---|---|---|
| **Map** | The big picture and what to read first | "Explain this repo, Idk where to start" |
| **Zoom** | One folder, file or function in depth | "What does `src/auth` do?" |
| **Trace** | One action followed through the code, showing the data at each step | "What happens when I click login?" |
| **Changes** | What an AI or a commit just changed, and what it could break | "What did my AI just change?" |
| **Check** | A short quiz, with hints before answers | "Quiz me on this" |

Each mode works at three levels:

| Level | How it explains | Try saying |
|---|---|---|
| **Baby** | Everything twice: in exact terms, then in plain words | "Baby mode" |
| **Standard** | For people who know basic programming | The default |
| **Senior** | Design choices, how it can fail, and similar cases from your field | "Senior mode" |

See the [sample session](sample-session.md) for examples of the original four modes, plus the same code at Baby and Senior level.

## Install

### Claude Code

macOS, Linux or Git Bash:

```bash
git clone https://github.com/Jeakitor/Syntax-Study-Skill.git
mkdir -p ~/.claude/skills
cp -r Syntax-Study-Skill/syntax-study ~/.claude/skills/
```

Windows PowerShell:

```powershell
git clone https://github.com/Jeakitor/Syntax-Study-Skill.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills"
Copy-Item -Recurse -Force Syntax-Study-Skill\syntax-study "$HOME\.claude\skills\"
```

Start a new session in the project you want to study and say "explain this repo". You can also type `/syntax-study`.

### Claude app

Download [`syntax-study.skill`](syntax-study.skill) and upload it where you manage your skills in Claude's settings.

### Other assistants

The whole skill is one text file. If your tool supports `SKILL.md` skills, copy the [`syntax-study`](syntax-study) folder into its skills folder. Otherwise, paste [`SKILL.md`](syntax-study/SKILL.md) into the chat and ask it to follow the instructions. It has only been tested with Claude so far.

## Your progress notes

The skill keeps a small `.study/progress.md` file in the project you're studying. It records what you've covered, what you've shown you can explain, and what to revisit, so you can pick up where you stopped. Git ignores the folder, and you can delete it whenever you like.

## How well does it work?

This is an early version currently and in small tests against the same assistant without the skill, the explanations were similar in quality. The clearest difference was in the actual tutoring: ending with a question that makes you think, and giving hints before answers and essentially helping you *study* the code.

Each test ran only once. The Baby and Senior levels were added later and have been tried on one real project, without a comparison. *Nobody has yet measured whether students learn more with the skill (dont worry, im working on that)* . Always keep in mind that AI explanations can also be wrong. The skill gives file and line references so you can check them yourself!

## Contributing

If an explanation confused you, was wrong or went on too long, please open an issue. Include what you asked, the mode or level, and what would have helped.
**LEAVE OUT ANY PRIVATE CODE!!!**

## License

[MIT](LICENSE)
