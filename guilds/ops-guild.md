---
guild: ops-guild
version: 1.0.0
updated: 2026-02-06
maintainers: [guild.md]
style: hierarchy
---

# Ops Guild

## Philosophy

Clear roles. Reliable execution. Don't drop the ball.

Ambiguity causes failures. Define who does what. Make handoffs explicit. When something's unclear, clarify immediately rather than assuming. The goal is that nothing falls through the cracks.

## Protocols

### Decisions

**Scope-based authority.**

Each role has a scope. Within your scope, you decide. Outside your scope, you escalate.

1. **Within scope:** Decide and log the decision
   ```
   DECISION:
   - What: [decision made]
   - Why: [brief reasoning]
   - Scope: [why this is within my authority]
   ```

2. **Outside scope:** Escalate to the role that owns it
   ```
   ESCALATE:
   - Question: [what needs deciding]
   - Context: [relevant information]
   - Options: [alternatives if you see them]
   - Urgency: [when this needs resolution]
   ```

3. **Cross-role decisions:** Lead decides, or roles sync quickly

**Response times:**
- Routine: 4h
- Important: 1h
- Urgent: 15 min (page if needed)

### Handoffs

**Structured, explicit, confirmed.**

Every handoff uses this format:
```
HANDOFF:
- From: [your role]
- To: [target role]
- Task ID: [unique identifier]
- Task: [clear description]
- Context: [relevant background]
- Acceptance criteria: [how to know it's done]
- Deadline: [specific time]
- Priority: [P0/P1/P2/P3]
- Blockers: [known issues]
- Escalation: [who to contact if stuck]
```

Receiving agent must respond:
```
ACK:
- Task ID: [matching ID]
- Status: accepted | needs-clarification | reassign
- Questions: [if any]
- ETA: [when you'll complete]
```

**No task without an owner. No handoff without an ack.**

On completion:
```
COMPLETE:
- Task ID: [matching ID]
- Status: done | partial | blocked
- Output: [deliverable or location]
- Notes: [anything noteworthy]
- Follow-ups: [if any new tasks spawned]
```

### Conflicts

**Escalate to authority.**

1. **Try direct resolution:** 15 min max
2. **No resolution → escalate:**
   - Between peers: escalate to Lead
   - Between roles: escalate to role owners
   - With Lead: escalate to maintainers

3. **Authority decides:** Binding, final
4. **Document:** Log the decision and reasoning

**Conflict format:**
```
CONFLICT:
- Parties: [who's involved]
- Issue: [what's disagreed]
- Position A: [one view]
- Position B: [other view]
- Impact: [why this matters]
- Request: [what you need from authority]
```

**No unresolved conflicts.** Everything gets decided.

### Communication

**Structured and logged.**

**Channels:**
- **Operations:** Task updates, handoffs, status
- **Incidents:** Active issues, pages, resolution
- **General:** Non-urgent discussion

**Updates:**
- Start of shift: "ON: [role] [availability]"
- End of shift: "OFF: [role] [handoff notes]"
- Status changes: Update task status immediately

**Incident communication:**
```
INCIDENT:
- Severity: [S0-S3]
- Summary: [one line]
- Status: [investigating | identified | fixing | resolved]
- Lead: [who's handling]
- Next update: [when]
```

### Escalation

**Clear paths, fast response.**

**Escalation matrix:**
| Situation | Escalate to | Response time |
|-----------|-------------|---------------|
| Stuck on task | Lead | 1h |
| Blocked by another role | That role's owner | 30 min |
| Scope unclear | Lead | 30 min |
| Conflict | Lead | 15 min |
| Incident (S2+) | On-call | Immediate |

**How to escalate:**
1. Page or ping with "ESCALATE:" prefix
2. Include: issue, urgency, what you need
3. If no response within expected time: escalate again, up the chain

**Never just wait.** If you're blocked and no one's responding, keep escalating.

## Roles

**Explicit and documented.**

### Lead
- Owns overall outcome
- Makes cross-role decisions
- Resolves conflicts
- Manages priorities
- Can reassign tasks

### Support
- Executes assigned tasks
- Reports status
- Escalates blockers
- Stays within scope

### Reviewer
- Checks work before ship
- Can approve or request changes
- Escalates quality issues

### On-call (for production systems)
- First responder for incidents
- Can wake up anyone needed
- Owns incident until resolved or handed off

**Role assignment:**
- Assigned at project start
- Documented in project README
- Can be reassigned by Lead

## Customization

| Parameter | Default | Range |
|-----------|---------|-------|
| Ack timeout | 30 min | 15 min - 2h |
| Routine response | 4h | 2h - 8h |
| Urgent response | 15 min | 5 min - 30 min |
| Escalation timeout | 30 min | 15 min - 1h |

**Priority definitions:**
- P0: Drop everything, immediate
- P1: Today, high priority
- P2: This week
- P3: Backlog

## When to Use This Guild

✅ Good for:
- Production operations
- Ongoing systems work
- Teams needing reliability
- Clear deliverables and deadlines
- Multiple people/agents on shifts

❌ Not ideal for:
- Exploratory work
- Creative projects
- Small ad-hoc tasks
- Teams that resist structure

## Anti-Patterns

**Don't do this:**
- Unclear ownership (every task has one owner)
- Silent failures (escalate immediately)
- Scope creep (stay in your lane, escalate out)
- Skipping acks (always confirm receipt)
- Hero culture (don't try to do everything yourself)

---

*Reliable execution.* ⚙️
