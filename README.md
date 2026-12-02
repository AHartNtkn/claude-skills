# claude-skills

Agent skills for Claude Code and claude.ai.

| Skill | What it does |
| --- | --- |
| [`mastery-learning`](skills/mastery-learning) | Tutors to mastery of any subject. Builds a prerequisite graph tipped at the learner's goal, tests down it to find what they already know, then teaches upward with a mastery gate at every step. Keeps a progress file so sessions can resume. |
| [`writing-specs`](skills/writing-specs) | Guides writing, revising and reviewing formal specifications (Lean blueprints, contracts, property bundles) before anything is built. |
| [`writing-for-humans`](skills/writing-for-humans) | Guides writing documents a person reads to understand or decide: conclusion first, defined terms, no padding. Its rules are backed by the sources in `evidence.md`. |

## Install

Claude Code: copy a skill folder into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project).

```bash
git clone https://github.com/AHartNtkn/claude-skills
cp -r claude-skills/skills/mastery-learning ~/.claude/skills/
```

claude.ai: zip a skill folder and upload it under Settings → Capabilities → Skills.
