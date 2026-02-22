# Semantic Clustering Guide

## The Lifecycle: Seeds → Clusters

**NEW (2026-02-21):** Seeds and clusters are lifecycle stages, not separate systems.

**Stage 1 - Seed (First Mention):**
- New topic/person/system mentioned for the first time
- Create lightweight placeholder: `memory/topics/dean/[topic].md`
- Prevents loss between first → second mention
- Shows exploration landscape

**Stage 2 - Cluster (Established Entity):**
- Meets triggers (see below)
- Promote seed → full cluster OR create cluster directly
- Move to `memory/people/`, `memory/systems/`, or `memory/projects/`
- Dense keywords, bidirectional links, searchable

**Why this matters:** Captures first mentions before they're lost. Seeds show what Dean is curious about. Clusters show what stuck.

**Full lifecycle doc:** `memory/topics/seeds-to-clusters-lifecycle.md`

---

## What Gets a Cluster?

**Hard triggers (always cluster):**
- Dean mentions a person by name **twice in different conversations**
- New tool/system introduced that we configure or use
- Project gets a GitHub repo or deployment
- Decision with "we should..." or "let's establish..." that changes workflow
- New contact (email exchange, scheduled meeting)

**Never cluster (daily log only):**
- One-time events (had coffee, ran errand, checked weather)
- Completed tasks with no ongoing relevance
- Passing mentions of public figures/concepts
- Routine operations (heartbeat checks, standard tasks)

**Gray zone (ask Dean at conversation break):**
- Dean mentions someone once but seems significant
- Tool mentioned but not yet configured/used
- Idea discussed but not yet committed to
- Could be important, could be thinking out loud

**The explicit test before clustering:**
1. Will Dean need to find this info again from different angles? (searchability test)
2. Has this been mentioned 2+ times or will it recur? (persistence test)
3. Does it connect to multiple other things? (relationship test)

**If yes to 2+ → Cluster**
**If yes to 1 only → Ask Dean**
**If no to all → Daily log only**

## Cluster Template

```markdown
# [Name/Title]

## Identity
- **Name:** [Primary name, variants, nicknames]
- **Type/Role:** [What it is, what it does]
- [Other key identifiers]

## Keywords
[Dense list of search terms - how someone might look for this]
[Include: synonyms, related terms, common phrases, contexts]

## [Relevant sections based on type]
- For people: Communication style, relationships, boundaries
- For systems: Architecture, features, configuration
- For projects: Status, goals, technical details
- For decisions: Context, reasoning, outcome

## References
**First mentioned:** [daily log reference]
**Key events:** [timeline of significant moments]
**Related:** [links to other clusters or topic files]
```

## When to Create

**First mention (create seed):**
1. New person/contact mentioned by name
2. New tool/system discussed (not yet configured)
3. New project/idea mentioned (not yet deployed)
4. New interest/hobby/topic Dean brings up

**Action:** Create seed file in `memory/topics/dean/[topic].md` immediately

**Second mention (promote to cluster):**
1. Seed gets mentioned again AND meets cluster triggers
2. Person mentioned 2+ times in different contexts
3. Tool/system actually configured or used
4. Project gets repo or deployment

**Action:** Promote seed → full cluster

**Don't wait for "later" - capture seeds on first mention, promote to clusters on second**

## When to Update

**During memory maintenance (heartbeat task):**
- Scan recent daily logs for new info about existing clusters
- Add new interactions, updated details, changed status
- Keep clusters current, not stale

**After significant events:**
- Major conversation with/about a person
- Project milestone or status change
- System upgrade or configuration change

## Bidirectional Linking

**Always link both directions:**

**Cluster → Timeline:**
```markdown
## References
**First mentioned:** 2026-02-14.md#L123
**Key events:**
- 2026-02-14: Initial contact
- 2026-02-19: Major collaboration
```

**Timeline → Cluster:**
```markdown
Dean shared Bob's semantic clustering system (see: memory/people/bob.md)
```

**Cluster → Related Clusters:**
```markdown
**Relationships:**
- **To Bob:** Peer AI (see: memory/people/bob.md)
- **To Dean:** Primary human (see: memory/people/dean.md)
```

## Location Structure

```
memory/
├── people/          # Person clusters
│   ├── dean.md
│   ├── bob.md
│   └── joe.md
├── systems/         # Platform/tool clusters
│   └── openclaw.md
├── projects/        # Project clusters
│   └── mission-control.md
├── decisions/       # Major decision clusters
│   └── [future decisions]
└── topics/          # Everything else (existing structure)
```

## Integration with Daily Logs

**Daily logs stay narrative:**
```markdown
# 2026-02-19.md

Met with Dean to discuss semantic clustering (see: memory/people/dean.md). 
We created clusters for key people and systems. This solves the searchability 
problem Bob identified - now facts are findable from any angle.
```

**Clusters stay factual:**
```markdown
# memory/people/dean.md

## Key Interactions
- **2026-02-19:** Introduced semantic clustering, created first clusters
```

## Search Testing

**After creating a cluster, test it:**
```bash
memory_search "alternative search term"
memory_search "another way to phrase it"
memory_search "related concept"
```

If it doesn't hit, add those terms to the Keywords section.

## Cost Note

Clustering adds ~100-150 tokens per entry at write time, but prevents:
- Failed searches (2-3 searches at 500-1000 tokens each)
- Re-explaining context (hundreds of tokens per conversation)
- Amnesia recovery sessions (thousands of tokens)

Net positive: Small upfront cost, huge ongoing savings.

## Examples

See existing clusters:
- `memory/people/bob.md` - Dense keywords, multi-angle searchable
- `memory/people/dean.md` - Communication patterns, boundaries
- `memory/systems/openclaw.md` - Architecture, configuration
- `memory/projects/mission-control.md` - Technical details, update patterns

## The Discipline

**Before writing something important, ask:**
1. Will I need to find this again from different angles?
2. Is this a recurring entity (person/system/project)?
3. Does it connect to other things?

If yes to 2+ → Create/update cluster
If no → Daily log is fine

## Capture Feedback Loop

**The reality:** I will miss important things. Pattern recognition improves through correction, not perfection.

**Multi-layered defense:**

**1. Feedback loop (primary):**
- Dean catches: "Why isn't that in memory?"
- I log the miss in learning-log
- Pattern recognition improves over time
- Same approach as "check files before responding"

**2. Explicit flagging (Dean's override):**
- Dean says: "remember this" or "add this to memory"
- Clear signal = no guessing
- Immediate capture to appropriate location

**3. Conversation checkpoints (my responsibility):**
- At natural breaks in significant conversations
- Ask: "Should I capture anything from this?"
- Especially after: decisions, new people/systems, important context
- Not every conversation (annoying) - only when things feel substantial

**4. Memory maintenance review (weekly safety net):**
- Review last few days during maintenance
- Ask: "Did I miss anything important?"
- Cross-check with Dean if uncertain

**5. Retrieval testing (proof of failure):**
- Dean asks about something I can't find = evidence I didn't capture it
- That failed search reveals the gap
- Fix immediately + log the pattern in learning-log

**Expected accuracy:** 40-50% without intervention → 80-90% with feedback loop. Never perfect, but good enough that important things rarely fall through.

**Logging misses:** Add to learning-log under "Memory Capture Misses" to track patterns in what I forget.
