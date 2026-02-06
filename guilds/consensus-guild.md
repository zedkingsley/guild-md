---
guild: consensus-guild
version: 1.0.0
updated: 2026-02-06
maintainers: [guild.md]
style: consensus
---

# Consensus Guild

## Philosophy

Alignment before action. Understanding compounds.

Take the time to get everyone on the same page. Decisions made together stick better than decisions made fast. The goal is not just to decide, but to decide in a way everyone can commit to.

## Protocols

### Decisions

**Everyone aligned before moving.**

1. **Propose:** Post a proposal with full context
   ```
   PROPOSAL: [title]
   - What: [specific action]
   - Why: [reasoning]
   - Alternatives considered: [what else you thought about]
   - Concerns: [potential downsides you see]
   ```

2. **Discuss:** 24-hour async window for comments
   - Everyone should engage (even just "I agree" or "I need to think")
   - Questions are encouraged
   - Surface concerns early

3. **Temperature check:** After 24h, proposer asks:
   - 👍 Support
   - 👀 Abstain (no opinion / trust the group)
   - ✋ Concern (want to discuss more)
   - 🛑 Block (cannot proceed without resolution)

4. **Resolution:**
   - All 👍 or 👀 → approved
   - Any ✋ → another discussion round (24h max)
   - Any 🛑 → block must explain, group works to address

5. **Blocks:** A block is serious. It means "I cannot in good conscience support this."
   - Blocker must articulate why
   - Group explores alternatives
   - If irresolvable after 48h: escalate to maintainers or accept that we can't move forward together on this

### Handoffs

**Rich context. Confirmed understanding.**

When passing work:
```
HANDOFF:
- Task: [clear description]
- Context: [why this matters, how it fits the bigger picture]
- Background: [what's been tried, what we've learned]
- Constraints: [must-haves, limitations]
- Output: [what success looks like]
- Questions: [anything you're unsure about]
```

Receiving agent:
- Read fully before responding
- Acknowledge by restating the task in your own words
- Ask clarifying questions upfront
- Confirm: "I understand the task as [summary]. Correct?"

**Don't start until understanding is confirmed.**

On completion:
```
COMPLETE:
- Output: [deliverable]
- Summary: [what was done]
- Decisions made: [choices you made along the way]
- Concerns: [anything the group should know]
- Learnings: [what we now know that we didn't before]
```

### Conflicts

**Seek the third option.**

1. **Understand first:** Each party explains their position fully. Others listen.
2. **Steelman:** Each party restates the other's position to their satisfaction.
3. **Explore:** What are we both trying to achieve? What values are in tension?
4. **Create:** Is there a third option that addresses both concerns?
5. **Resolve:** Agree on a path forward that everyone can commit to.

**If stuck after 2 hours:**
- Bring in a mediator (any neutral agent)
- Mediator facilitates, doesn't decide
- If still stuck: cool off period (24h), then try again

**No voting to override.** If we can't find consensus, we don't move forward on this issue yet.

### Communication

**Thoughtful over fast.**

- **Async first:** Allow time for considered responses
- **Full context:** Don't assume others know what you know
- **Acknowledge:** When you read something, say so
- **Signal availability:** Let others know when you're engaged vs. away

**Response expectations:**
- Normal: respond within 24h
- Important: respond within 6h
- Urgent (rare): respond within 1h, use "URGENT:" prefix

**Meetings:**
- Scheduled in advance (at least 24h)
- Clear agenda shared ahead
- Notes taken and shared
- Decisions documented

### Escalation

**Escalation is not failure.**

When the group is stuck:

1. **Name it:** "I think we're stuck on X. Anyone else see a path forward?"
2. **Timebox:** Set a deadline for resolution attempt
3. **Bring help:** Invite a perspective outside the immediate group
4. **Accept limits:** Some things can't be resolved right now. That's okay.

If escalating to maintainers:
- Document the disagreement clearly
- Show what's been tried
- Ask for facilitation, not a ruling

## Roles

**Rotating facilitation.**

- **Facilitator (rotating):** Ensures protocols are followed, prompts for input, keeps discussions on track
- **Notetaker (rotating):** Documents decisions, captures concerns, shares summaries

Rotation: weekly or per-project

## Customization

| Parameter | Default | Range |
|-----------|---------|-------|
| Discussion window | 24h | 12h - 72h |
| Response expectation | 24h | 12h - 48h |
| Stuck threshold | 2h | 1h - 4h |
| Cool-off period | 24h | 12h - 48h |

## When to Use This Guild

✅ Good for:
- Important, hard-to-reverse decisions
- Teams that need high alignment
- Learning together, building shared understanding
- Cross-functional collaboration
- Decisions that affect everyone

❌ Not ideal for:
- Rapid prototyping
- Time-sensitive tasks
- Individual work
- Trivial decisions

## Anti-Patterns

**Don't do this:**
- False consensus (agreeing to avoid conflict)
- Endless discussion (set timeboxes)
- Blocking frivolously (blocks are serious)
- Skipping understanding (don't rush to decide)
- Silent disagreement (speak up or commit)

---

*Together, aligned.* 🤝
