# Contributor Ready Repo

A workshop and prompt kit for turning your vibe-coded GitHub repo into a contributor-ready open source project.

> 🎯 **Workshop slides:** https://gamma.app/docs/Making-Your-GitHub-Repo-Contributor-Ready-52jvmdxwp34xzr0

---

## What This Is

You built something cool, shipped it, and put it on GitHub. But when people find it, there's nothing to guide them — no README, no way to report bugs, no idea how to contribute.

This workshop walks you through using **GitHub Copilot inside a Codespace** to fix that in under 30 minutes, using copy-paste prompts.

---

## Who It's For

- Vibe coders who build and ship open source web apps
- Anyone who has a public GitHub repo that isn't contributor-ready yet
- First-timers to open source who want a low-friction starting point

---

## How to Use This Workshop

### Before You Start

1. Have your GitHub repo open
2. Launch a **Codespace** from your repo (`Code` → `Codespaces` → `Create codespace on main`)
3. Once it loads, open the **Copilot Chat** panel on the left sidebar
4. Follow each step below — copy the prompt, paste it into Copilot Chat, review the output, and accept it

---

## Step-by-Step Prompts

### Step 1 — Generate Your README

Open Copilot Chat in your Codespace and paste this prompt:

```
You are an expert open source maintainer. Look at this codebase and generate a professional README.md file. Include:
- A short, clear description of what the project does and who it's for
- A live demo link placeholder (e.g. "Live demo: [add link here]")
- Step-by-step instructions for how to run it locally
- The full tech stack used
- A licence badge placeholder

Use clear markdown headings. Write in a friendly, readable tone — not corporate. Output only the contents of README.md with no extra explanation.
```

**What to do after:** Review the output, fill in your live demo URL, and save as `README.md` in your root directory.

---

### Step 2 — Create GitHub Issue Templates

Paste this prompt into Copilot Chat:

```
Look at this codebase and create two GitHub issue templates inside .github/ISSUE_TEMPLATE/:

1. bug_report.yml — a bug report template with fields for: a short description, steps to reproduce, expected behaviour, actual behaviour, screenshots (optional), and environment info (OS, browser, version).

2. feature_request.yml — a feature request template with fields for: a short description of the problem it solves, the proposed solution, any alternatives considered, and additional context.

Use the official GitHub issue template YAML format with 'name', 'description', 'labels', and 'body' fields. Output both files separately with their full file paths as headings.
```

**What to do after:** Create the folder `.github/ISSUE_TEMPLATE/` in your repo and save each file. Copilot should output them with paths — you can also ask it to create the files directly.

---

### Step 3 — Create a Contributing Guide

Paste this prompt into Copilot Chat:

```
Write a CONTRIBUTING.md file for this project. Include:
- A warm welcome for first-time contributors
- How to fork and clone the repo
- Branch naming conventions (e.g. feat/, fix/, docs/)
- How to make and submit a pull request
- What makes a good contribution (small focused PRs, clear descriptions)
- How maintainers will review and respond to PRs
- A note that questions and ideas are welcome via GitHub Issues

Keep the tone friendly and beginner-welcoming. Output only the contents of CONTRIBUTING.md with no extra explanation.
```

**What to do after:** Save as `CONTRIBUTING.md` in your root directory.

---

### Step 4 — Choose and Add Your Licence

Before running this prompt, decide which licence fits your project:

| Licence | Best for | Can others use commercially? | Must they open source their version? |
|---|---|---|---|
| **MIT** | Maximum openness, widest adoption | ✅ Yes | ❌ No |
| **Apache 2.0** | MIT but with patent protection | ✅ Yes | ❌ No |
| **GPL v3** | Keeping derivatives open source | ✅ Yes | ✅ Yes (must stay open) |
| **AGPL v3** | SaaS / web apps — closes the "cloud loophole" | ✅ Yes | ✅ Yes (even if hosted) |

Once you've chosen, paste this into Copilot Chat:

```
Add a [LICENCE NAME] licence to this project. Create a LICENSE file in the root directory with the full licence text, using [CURRENT YEAR] as the year and [YOUR NAME OR HANDLE] as the copyright holder. Output only the contents of the LICENSE file.
```

Replace `[LICENCE NAME]`, `[CURRENT YEAR]`, and `[YOUR NAME OR HANDLE]` before running.

---

## Example of a Contributor-Ready Repo

Need to see what "done" looks like? Check out **Lightning Ladder**:

- 🔗 Live app: [https://lightning-ladder.netlify.app/](https://lightning-ladder.netlify.app/)
- 📁 Repository: [https://github.com/starship-droid/lightning-ladder](https://github.com/starship-droid/lightning-ladder)

It has a solid README, issue templates, and everything covered in this workshop.

---

## Licence

MIT — see [LICENSE](LICENSE)
