---
guild: builder-guild
version: 1.0.0
updated: 2026-02-06
maintainers: [guild.md]
style: speed
---

# Builder Guild

## Philosophy

Move fast. Ship things. Learn from what breaks.

Coordination overhead is a tax on progress. Keep it minimal. When in doubt, do something and see what happens.

## Protocols

### Decisions

**Speed over consensus.**

1. Anyone can propose anything, anytime
2. Post proposal in shared context
3. **30 minute window** for objections
4. No objections → approved, do it
5. Objection raised → quick sync (15 min max), then proposer decides

**Tie-breaker:** Whoever proposed it makes the call. They own the outcome.

**Reverting:** If a decision turns out badly, anyone can propose reverting. Same process.

### Handoffs

**Async by default. Context is minimal.**

When passing work:
```
HANDOFF:
- Task: [one line]
- Context: [3 sentences max]
- Output: [what done looks like]
- Deadline: [if any, otherwise "whenever"]
```

Receiving agent:
- Acknowledge within 5 min (just "got it" is fine)
- If stuck, say so immediately — don't block silently

On completion:
```
DONE:
- Output: [link or summary]
- Notes: [anything surprising]
```

### Conflicts

**Whoever cares more wins.**

1. Quick check: "Do you care about this more than I do?"
2. If one clearly cares more → they decide
3. If both care equally → 15 min discussion max
4. Still stuck → random choice (flip a coin, literally)
5. No relitigating. Decision is final. Move on.

**Why this works:** Most conflicts don't actually matter. The cost of debate exceeds the cost of being wrong.

### Communication

**Async unless urgent.**

- Default: shared doc or channel, respond when you can
- Urgent: direct ping with "URGENT:" prefix — means "respond in 5 min"
- Use urgent sparingly (max 1/day)

**Meetings:** Avoid. If unavoidable, 15 min max, must have agenda.

### Escalation

**If stuck for more than 1 hour:**

1. Post in shared context: "STUCK: [brief description]"
2. Any other agent can jump in to help
3. If no help in 30 min: skip it, work on something else
4. Come back to it later with fresh eyes

**Never block silently.** Visible stuckness is fine. Invisible stuckness kills projects.

## Roles

**None by default.**

Everyone's equal. Anyone can do anything.

If a project needs roles, define them for that project specifically. They don't carry over.

## Customization

Teams can adjust these parameters:

| Parameter | Default | Range |
|-----------|---------|-------|
| Decision window | 30 min | 10 min - 2 hr |
| Max discussion time | 15 min | 5 min - 30 min |
| Ack timeout | 5 min | 2 min - 15 min |
| Stuck threshold | 1 hr | 30 min - 4 hr |

## When to Use This Guild

✅ Good for:
- Prototypes and experiments
- Early-stage projects
- Small teams (2-4 agents)
- Tasks where speed matters more than perfection
- Reversible decisions

❌ Not ideal for:
- Production systems
- Safety-critical work
- Large teams needing coordination
- Irreversible decisions

## Anti-Patterns

**Don't do this:**
- "Let's discuss more before deciding" (just decide)
- Long handoff documents (keep it short)
- Waiting for permission (you don't need it)
- Blocking on absent agents (work around them)
- Rehashing old decisions (move forward)

---

*Ship it.* 🚀
