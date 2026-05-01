# Skills to Build

Skills are slash commands for recurring workflows. Each skill lives in `.claude/skills/[skill-name]/SKILL.md`.

This file is pre-populated during onboarding based on your Section 7 answers. Add new skills here as you identify recurring patterns — if you've asked Claude to do the same thing 3 times, it's time for a skill.

To build a skill: **"Let's build the [skill-name] skill."**

---

## Backlog

*Populated during onboarding — see your specific workflow needs below.*

| Skill | Slash command | What it does | Pain point it solves |
|-------|--------------|-------------|---------------------|
| Weekly Review | `/weekly-review` | Runs the structured weekly review template, prompts each section, saves to archives/ | Weekly review happens inconsistently or gets skipped |
| Meeting Brief | `/meeting-brief` | Generates pre-meeting prep card using stakeholder context + agenda | Meetings happen without prep; context lives in your head |
| Research | `/research [topic]` | Runs targeted research on a topic, saves a markdown report | Research tasks pile up or go to browser instead of CoS |
| Decision Log | `/log-decision` | Walks through the ADR template, files the decision record in decisions/ | Important decisions undocumented; reasoning gets lost |
| Client Update | `/client-update [name]` | Drafts a status update for a specific client using context/stakeholders.md | Client communication is ad hoc, takes longer than it should |
| Weekly Brief | `/weekly-brief` | Generates a Monday briefing: priority stack, commitments due, calendar, flags | Mondays start without a clear picture of the week |

*After onboarding, Claude will replace or extend this table with skills specific to your workflows.*

---

## How to Build a Skill

When you're ready to build one:

1. Tell Claude: "Let's build the [skill-name] skill"
2. Claude will draft `SKILL.md` — the prompt that defines the skill's behavior
3. You test it, iterate, and approve
4. Claude adds the skill to the active skills section of `CLAUDE.md`

Skills can also use sub-agents (Haiku for cheaper/faster research tasks) and MCP integrations (if you have them connected). Mention those requirements when you start building.

---

## Active Skills

*Moved here from backlog as skills are built and activated.*

None yet.
