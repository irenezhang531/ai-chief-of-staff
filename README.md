# AI Chief of Staff for Claude Code

**Not an executive assistant. A Chief of Staff.**

An executive assistant does what you ask. A Chief of Staff manages the operating system of your work — tracking commitments you made, flagging when your calendar doesn't match your priorities, maintaining your weekly cadence, and surfacing the things that keep falling through the cracks.

This repository is a self-installable Claude Code setup that turns Claude into your personalized Chief of Staff in about 30 minutes.

---

## Before and After

**Before:** Claude answers questions when you ask them. Every session, you re-explain your context, your priorities, your stakeholders. It's smart but amnesiac.

**After:** Claude knows your priorities, your weekly cadence, your key relationships, your open commitments, and your blind spots. It flags when a new request doesn't map to your stated priorities. It runs your weekly review. It drafts meeting briefs with the right context already loaded. It tracks what you said you'd do and surfaces it when the deadline approaches.

---

## What You Get After Onboarding

- A personalized `CLAUDE.md` encoding your operating model as Chief of Staff
- Six populated context files: who you are, what you're focused on, who matters, how your week runs, where you're headed
- A **stakeholder map** — not just your team, but investors, clients, co-investors, partners, and advisors
- A **"Falling Through the Cracks" accountability list** that Claude surfaces proactively every week
- Four production-ready templates: weekly review, meeting brief, ADR-style decision record, session summary
- A **skills backlog** (SKILLS-TO-BUILD.md) pre-populated based on your specific workflows

---

## Prerequisites

- [Claude Code](https://claude.ai/code) (CLI or VS Code extension)
- A Claude account (Pro or higher recommended for context window)
- 25–35 minutes for onboarding

---

## Installation — 3 Steps

**Step 1: Clone the repository**

```bash
git clone https://github.com/[your-handle]/ai-chief-of-staff.git my-chief-of-staff
cd my-chief-of-staff
```

**Step 2: Open in Claude Code**

```bash
# CLI
claude

# Or open the folder in VS Code and use the Claude Code extension
code .
```

**Step 3: Paste the initialization prompt**

Open `INITIALIZE.md`, copy the entire file contents, paste into Claude Code, and press Enter.

Claude will guide you through the rest. You'll answer 7 sections of questions — Claude interviews you, then builds your personalized setup.

---

## What the Onboarding Covers

Claude interviews you across 7 sections:

| # | Section | What it produces |
|---|---------|-----------------|
| 1 | You | `context/me.md` — your profile, working style, #1 priority |
| 2 | Business / Work | `context/work.md` — org, products, tools, MCP integrations |
| 3 | Stakeholders | `context/stakeholders.md` — team + investors, clients, partners, vendors |
| 4 | Priorities, Goals, Projects | `context/current-priorities.md` + `context/goals.md` |
| 5 | Operating Cadence | `context/operating-cadence.md` — weekly rhythm, "falling through the cracks," blind spots |
| 6 | Communication Preferences | `.claude/rules/communication-style.md` |
| 7 | What You Want Help With | `SKILLS-TO-BUILD.md` — 5–8 skills pre-populated from your answers |

After the interview, Claude writes all files, delivers your first briefing as Chief of Staff, and creates the initial git commit.

---

## Repository Structure

```
INITIALIZE.md              ← Start here. Paste this into Claude Code.
CLAUDE.md                  ← Chief of Staff brain (personalized during onboarding)
SKILLS-TO-BUILD.md         ← Skill backlog (pre-populated during onboarding)

context/                   ← Your personal files (gitignored — stays on your machine)
  me.md                    ← Who you are
  work.md                  ← Your business/work
  stakeholders.md          ← Team + external relationships + vendors
  current-priorities.md    ← This quarter's focus + commitments tracker
  goals.md                 ← Annual and horizon goals
  operating-cadence.md     ← Weekly rhythm + accountability list + blind spots

templates/
  weekly-review.md         ← Structured weekly cadence
  meeting-brief.md         ← Pre/post-meeting prep card
  decision-record.md       ← ADR-style decision capture
  session-summary.md       ← End-of-session capture

decisions/                 ← Decision records filed here
projects/                  ← One folder per active project
references/sops/           ← Standard operating procedures
references/examples/       ← Style guides, example outputs
archives/                  ← Completed projects, old reviews
.claude/rules/             ← Filled during onboarding (communication style, etc.)
.claude/skills/            ← Empty until you build skills
```

---

## How the Chief of Staff Behaves

Four behaviors are baked into `CLAUDE.md` and active every session:

**Commitment Tracking** — When you make a commitment in conversation, Claude flags it and logs it. At session start, it surfaces anything due within 3 days.

**Strategic Alignment Checking** — When a new request arrives, Claude checks whether it maps to your stated priorities. If not: "This doesn't connect to your current priorities — proceed anyway?" Flag, not blocker.

**Cadence Awareness** — Claude knows what day type it is from your operating cadence. On your weekly review day, it offers to run the review. If something from your "Falling Through the Cracks" list hasn't moved in 7+ days, it says so.

**Blind Spot Monitoring** — When a situation resembles a pattern from your retrospective answers during onboarding, Claude flags it before you commit.

---

## Privacy

Everything in `context/` is **gitignored by default**. Your personal information, stakeholder notes, revenue figures, and strategic priorities stay on your machine and are never pushed to GitHub.

If you want to version your context (useful for change-tracking), use a **private repository** and remove `context/` from `.gitignore`. Do not do this with a public fork.

---

## Building Skills

Skills are slash commands for recurring workflows. They live in `.claude/skills/[skill-name]/SKILL.md`.

After onboarding, `SKILLS-TO-BUILD.md` will have 5–8 skills pre-identified from your Section 7 answers. To build one:

> "Let's build the [skill-name] skill."

Claude will create the skill file, test it, and add it to `CLAUDE.md`. The same workflow you've done 3+ times is a skill.

---

## Maintenance

After onboarding, almost nothing is required:

| When | What |
|------|------|
| When priorities shift | Tell Claude "my priorities have changed" — it will update `context/current-priorities.md` |
| Monthly | Glance at `context/current-priorities.md` — update if stale |
| Quarterly | Update `context/goals.md` with new goals and milestones |
| After important meetings | File a decision record: "log this decision" |
| To add a skill | "Let's build a skill for [X]" |
| To remember something permanently | "Remember that I always want X" |

---

## Background

Built on the Claude Code skill and context framework. Inspired by Nate Herk's ["Turn Claude Code Into Your Executive Assistant"](https://www.youtube.com/watch?v=mi4hcipESKQ) tutorial, extended into a full Chief of Staff operating model with proactive behaviors, a stakeholder-aware context system, and structured templates for the recurring work of managing a business or fund.

Designed for operators, investors, and knowledge workers who want Claude to function as a strategic thought partner — not just a smart text editor.

---

## License

MIT — clone, fork, and adapt freely. If you build something interesting on top of this, share it.
