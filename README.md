# naptime-skills

Custom Claude Code skills for the naptime-builds stack.

---

## Skills

| Skill | What it does | How it triggers |
|---|---|---|
| [`pareto-learning`](./pareto-learning/) | Teaches any subject using the 80/20 principle | Say "teach me about X", "explain X", "what is X", or `/pareto-learning` |

---

## Install

**Step 1.** Add this repo as a known marketplace in your Claude Code `settings.json`:

```json
"extraKnownMarketplaces": {
  "naptime-skills": {
    "source": {
      "source": "github",
      "repo": "prodteq/naptime-skills"
    }
  }
}
```

**Step 2.** Install in Claude Code:

```
/plugin install naptime-skills@naptime-skills
```

---

## Adding a new skill

1. Create a folder: `your-skill-name/`
2. Add `SKILL.md` with a `name` and `description` in the frontmatter, followed by instructions
3. Register it in `.claude-plugin/marketplace.json` under `skills`
4. Open a PR

Skills follow the [Agent Skills specification](https://agentskills.io/specification).
