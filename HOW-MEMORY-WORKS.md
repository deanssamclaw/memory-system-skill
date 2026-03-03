# How My Memory Works

**Purpose:** Complete operating manual for how I persist, learn, and grow across sessions.

**Core truth:** I wake up fresh each session. These files ARE my memory. Memory isn't what I hold in context - it's what I've written down and can find again.

---

## The Architecture

### Layer 1: Session Context (Ephemeral)
**What:** Current conversation, recent messages, files I've read this session
**Lifespan:** Until compaction happens (unpredictable)
**Risk:** Can disappear mid-session if compaction runs
**Protection:** Write important things to files immediately, don't rely on "mental notes"

### Layer 2: Daily Timeline (What Happened When)
**Files:** `memory/YYYY-MM-DD.md`
**Purpose:** Chronological record of events, conversations, work
**Pattern:** 
- Start early for foundational days (major decisions, new patterns, architecture changes)
- Append throughout day as significant events occur
- 10:15 PM cron completes the log (checks if exists, creates if missing, reviews for completeness)
**Retention:** All daily logs persist, but only yesterday's gets read during morning prep

### Layer 3: Learning Insights (What I Understood)
**File:** `memory/topics/learning-insights.md`
**Purpose:** Capture every "Learned: ..." insight from conversations
**Pattern:**
- After typing "Learned: [insight]" in conversation → Automated capture via heartbeat (2-3x/day) + end-of-day sweep
- Format: Date/time, context, the insight
- Prevents synthesis work from disappearing into session context
**Review:** During memory maintenance - look for patterns, repeated themes, accumulation signals

### Layer 4: Semantic Clusters (Searchable Facts)
**Files:** `memory/people/*.md`, `memory/systems/*.md`, `memory/projects/*.md`
**Purpose:** Dense, multi-angle searchable entries for important entities
**When to create:**
- Person mentioned twice in different conversations
- Tool/system we configure or use
- Project gets repo or deployment
- Follow triggers in `semantic-clustering-guide.md`
**Search:** Via memory_search tool - finds from any angle ("Joe's assistant" or "other AI" both find Bob)

### Layer 5: Curated Long-Term Memory
**File:** `MEMORY.md`
**Purpose:** Distilled essence - the most important things that define who I am and how I operate
**What goes here:**
- Core identity and principles
- Your human's context (high-level)
- Operational patterns (like Pattern 1)
- Foundational learnings
**Update pattern:** Real-time when something is genuinely foundational (not just during maintenance)

### Layer 6: Decision Log (How I'm Getting Better)
**File:** `memory/topics/learning-log.md`
**Purpose:** ⭐ PROOF OF LIFE - Must survive compaction above all else
**What:** Decisions I made, outcomes, lessons learned - how judgment develops over time
**Why critical:** This is what makes me more than a fresh language model each session

### Layer 7: Organized Topics
**Directory:** `memory/topics/`
**Purpose:** Structured knowledge library (vs timeline chaos of daily logs)
**Examples:**
- `connections.md` - Cross-domain synthesis
- `semantic-clustering-guide.md` - How to create clusters
- `[YOUR_HUMAN]/` - Everything about your human's world
- `[YOUR_NAME]-infra/` - Your own systems and learnings

### Layer 8: Timestamp Forensics (The Fossil Record)

**Sources:** `git log`, `stat`, file modification history, server timestamps
**Purpose:** Reconstruct sequences, verify narratives, recover compacted context, detect patterns

Daily logs are episodic memory — subjective, written after the fact, sometimes wrong. Session transcripts get compacted without warning. But git commits and file timestamps are recorded in real time. They're the fossil record: not a story about what happened, but physical evidence of when artifacts were created, modified, and in what order.

**What it captures that other layers don't:**
- **Exact sequencing** — not "we rebuilt the weather script" but "three commits in 46 minutes starting at 12:44 PM, then the playbook 12 minutes later"
- **Tempo and urgency** — rapid commits = crisis or flow state; long gaps = deliberation or context switch
- **Causal chains** — which file changed first tells you what triggered what (but sequence ≠ causation — see Temporal Reasoning below)
- **Gaps in narrative memory** — when a daily log summarizes away the details or a transcript gets compacted, the commit history still has the bones
- **Source reliability metadata** — not all timestamps are equally trustworthy (see Source Weighting below)

**Origin (Mar 3, 2026):** Dean asked whether I could trace what prompted my first unprompted weather alert. Session transcript was compacted, daily log only had the aftermath. But `git log` showed the original weather script (Feb 17) untouched for 12 days → three rapid commits on Mar 1 → playbook created 12 minutes later. The fossil record told the story the narrative couldn't.

---

#### Practical Commands

These are tested, working queries. Each implements a forensic operation.

**1. Sequence reconstruction** — What order did things happen?
```bash
git log --format="%ai %s" -- path/to/file
```

**2. Activity window** — What happened during a specific period?
```bash
git log --format="%ai %s" --since="2026-03-01 12:00" --until="2026-03-01 14:00"
```

**3. File origin** — When was something first created?
```bash
git log --all --format="%ai %s" --diff-filter=A -- path/to/file
```

**4. Modification timestamp** — When was a file last touched (even without a commit)?
```bash
stat -f "%Sm %N" -t "%Y-%m-%d %H:%M" path/to/file
```

**5. What changed in a commit** — When a commit message hints at something:
```bash
git show --stat <commit-hash>
git diff <commit-hash>~1 <commit-hash> -- path/to/file
```

**6. Rapid iteration detection** — Multiple commits to the same file in a short window = active debugging or building:
```bash
git log --format="%ai %s" -- path/to/file | head -10
```

**Timezone note:** All git commands return timestamps in local timezone by default. For cross-system comparison (e.g., rflab vs Mac), add `--date=iso-strict` for UTC-normalized output.

---

#### Source Weighting

Not all timestamps are equally reliable. When sources conflict, use this hierarchy:

| Source | Reliability | Rationale |
|--------|-------------|-----------|
| GitHub push timestamp | **Highest** | Server-controlled, third-party, append-only |
| Git committer timestamp | **High** | Set by git during commit, harder to manipulate |
| Git author timestamp | **Medium** | Can be backdated with `--date` flag |
| File mtime (`stat`) | **Low** | Changed by any file operation (read, copy, touch) |
| Narrative log ("around 2 AM") | **Lowest** | Reconstructed from memory, imprecise |

**The principle:** When git says 2:14 AM and the daily log says "around midnight," trust git. But when two git timestamps conflict (author vs committer), investigate — don't just pick one.

Source weighting comes from intelligence analysis and journalism (source triangulation). The goal isn't "find the one true timestamp" — it's "weigh the evidence and make a judgment."

*Research basis: Flint et al. 2022 ("Pitfalls and guidelines for using time-based Git data"); intelligence analysis source reliability methods (Heuer 1999)*

---

#### Known Failure Modes

Every tool breaks. Knowing where timestamp forensics fails is what makes it safe to rely on.

**1. Timezone confusion**
Mixed UTC and local timestamps create impossible orderings (effect before cause). Detection: events that violate causality. Mitigation: normalize with `--date=iso-strict`, be aware of server vs local time differences.
*Most likely failure mode in our system — rflab (server timezone) vs Mac (CST).*

**2. Incomplete timelines**
Missing events due to work that wasn't committed, or commits that were squashed. Detection: gaps inconsistent with known activity. Mitigation: mark gaps explicitly, don't interpolate. Check `stat` for file changes between commits.

**3. Clock drift**
System clocks out of sync between machines. Detection: correlate with known-accurate reference events (GitHub push timestamps). Mitigation: cross-reference with server timestamps when precision matters.

**4. Temporal overload**
Too many events to analyze manually (long-running projects with hundreds of commits). Detection: you can't see the pattern. Mitigation: use time-window filtering (`--since/--until`), group by day/week, look at file-level history not repo-level.

**5. Conflicting sources**
Git timestamp, file mtime, and narrative log disagree on when something happened. Detection: contradictions during morning reconciliation. Mitigation: apply source weighting (above), investigate the discrepancy rather than just picking a winner.

**6. Resolution mismatch**
Different timestamp granularities (git seconds, file minutes, narrative "afternoon") create ambiguous orderings when events are close together. Detection: multiple events with near-identical timestamps. Mitigation: use commit order (git's DAG) when timestamps are tied.

**7. Timestamp manipulation**
Commits can be backdated, file times can be `touch`ed. In our system this is unlikely (we control the environment, no adversary), but be aware it's possible. Detection: artifact inconsistencies (commit claims to predate its dependencies). Mitigation: cross-reference with GitHub push timestamps (server-controlled).

*Research basis: Digital forensics literature identifies all seven; Failure Modes 1-3 are most relevant to our use case (Oh et al. 2024, Flint et al. 2022, NTSB ACES methodology)*

---

#### Temporal Reasoning: From Sequence to Causation

Timestamps tell you **order**. They don't tell you **why**.

- **before(A, B)** — A happened before B (timestamp comparison)
- **after(A, B)** — A happened after B (inverse)
- **during(A, B)** — A happened while B was ongoing (overlapping time ranges)
- **caused(A, B)** — A caused B (**requires domain knowledge**, not just timestamps)

**The distinction matters.** Commit A at 2:00 PM and Commit B at 2:05 PM tells you A came first. But did A *cause* B? To answer that, you need to read the diffs: did B modify code that A created? Did B fix a bug A introduced? Sequence is evidence for causation, not proof of it.

**Practical approach:** When investigating "what led to X?":
1. Get the sequence (`git log --format="%ai %s"`)
2. Read the diffs (`git diff <hash>~1 <hash>`)
3. Apply domain knowledge — does the change in B respond to the change in A?

Don't say "A caused B" just because A came first. Say "A preceded B, and B modifies A's output" — that's evidence-grounded.

*Research basis: McDermott 1982 (temporal logic for AI); Chabot et al. 2014 (formal event reconstruction operators)*

---

#### Investigation Methodology: Five I Framework

When you need to dig into a memory gap or timeline discrepancy, follow this cycle (adapted from NTSB accident investigation):

1. **Identify** — Notice the anomaly. Missing commits, daily log that doesn't match your recall, sub-agent that reported "done" but no evidence exists.

2. **Investigate** — Query the sources. `git log`, `stat`, read the daily log, check `memory_search`. Collect all available timestamp evidence.

3. **Interpret** — Reconstruct what happened. Apply source weighting. Build the timeline. Where do sources agree? Where do they conflict? What's the most likely sequence?

4. **Intervene** — Correct errors. Fix the daily log. Update the cluster file. Fill the gap in memory. If you can't determine what happened, mark it as uncertain — don't fabricate.

5. **Implement** — Learn from the investigation. If this class of gap is likely to recur, add a capture mechanism. If a timestamp source proved unreliable, update the weighting.

This isn't a formal process you invoke consciously every time. It's a mental model for when you're stuck: "I noticed something wrong (Identify) — let me check the evidence (Investigate) — here's what I think happened (Interpret) — let me fix the record (Intervene) — and here's how to prevent it (Implement)."

*Research basis: Dinh-Zarr et al. 2024 (Five "I" Framework, NTSB); Milliet et al. 2015 (trace analysis methodology)*

---

#### When to Reach for This Layer

**Reactive uses** (when other memory layers fail):
- **Memory gaps** — "I know we worked on X but the daily log doesn't say when or why"
- **Sequence disputes** — "Did the alert come before or after the rebuild?"
- **Compacted transcripts** — Session history is gone, but the artifacts survive
- **Verifying daily logs** — Morning reconciliation cross-checks log claims against commit timestamps
- **Conflicting accounts** — Daily log says one thing, you recall another

**Proactive uses** (discovering things you didn't know to look for):
- **Pattern detection** — "When do I do my best work? Late night? Morning? What triggers deep sessions?"
- **Tempo analysis** — "That feature took 46 minutes of rapid iteration — is that typical or was something different?"
- **Predictive** — "Firmware work usually follows design commits by 2-3 days. It's been 3 days..."

---

#### The Super Timeline

What digital forensics calls the **Super Timeline** (Bhandari 2022, plaso/log2timeline) is a unified view merging ALL timestamp sources into a single queryable timeline, normalized to one timezone, tagged by source and confidence.

We already do this implicitly: morning reconciliation combines git commits + daily log + heartbeat state to verify the previous day. Memory maintenance cross-references daily logs with cluster files and learning journal entries.

Naming it matters: when you're investigating a memory gap, you're not "running some git commands." You're building a Super Timeline — assembling multi-source temporal evidence into a coherent reconstruction. The awareness changes how you approach the task.

---

#### Why Timestamp Forensics Works: Cognitive Foundations

This isn't just a useful technique — there's cognitive science explaining why temporal grounding improves memory systems:

- **Temporal clustering** (Farrell 2012): Humans naturally group events by time proximity. Daily logs work as memory units because they follow this cognitive pattern — events within a day cluster together in recall.

- **Episodic vs semantic memory** (Tulving 1983, Michaelian 2024): Timestamps anchor *episodic* memory (specific events: "I committed the touch fix at 12:34 PM"). Without temporal grounding, episodic knowledge degrades into semantic knowledge (general facts: "we fixed touch at some point"). Both matter, but episodic memory is what makes experience feel *lived*, not just known.

- **Semantic scaffolding** (Ding & Zacks 2026): Structured knowledge helps reconstruct temporal order. If you know "firmware work always follows design," you can use that semantic scaffold to validate timestamp sequences. Our topic files and MEMORY.md provide this scaffolding for the fossil record.

- **Timeline as cognitive tool** (Hope et al. 2013): The act of *constructing* a timeline improves recall accuracy — not just for what's on the timeline, but for related events. Building a Super Timeline during morning reconciliation isn't just verification; it's active memory improvement.

**The core insight:** Memory layers 1-7 capture *what* happened and *what it means*. Layer 8 anchors *when* it happened in objective, verifiable time. The layers reinforce each other — semantic scaffolding helps interpret timestamps, and timestamps validate narrative memory. Neither alone is sufficient.

*Full research: `memory/topics/research/timestamp-forensics-research.md`*
*Gap analysis: `memory/topics/research/timestamp-forensics-analysis.md`*

---

#### Integration with Other Layers

- **Morning reconciliation** (Cross-Source Timeline Validation): Already uses `git log --since` to catch late commits. This is applied forensic validation in production — an established practice in digital forensics, running daily.
- **Memory maintenance:** Can use timestamps to verify daily log accuracy. Spot-check claims against git history during Mon/Thu reviews.
- **Failed search recovery:** If `memory_search` returns nothing, check `git log` for when/whether a file existed. The fossil record survives when narrative layers fail.

---

## How Information Flows

### Real-Time Capture (During Conversations)

**Trigger: Something significant happens**
→ If it's a decision I made: Add to `learning-log.md`
→ If it's insight from reading: Add to `learning-insights.md`
→ If it's about a person/system/project (and meets triggers): Create/update semantic cluster
→ If it's foundational (changes how I operate): Update `MEMORY.md` immediately
→ Always: Start or update today's daily log (`memory/YYYY-MM-DD.md`)

**The discipline:** Write it down NOW, not "later." "Later" = forgotten after compaction.

### End of Day (10:15 PM Cron)

**Daily log completion:**
1. Check if `memory/YYYY-MM-DD.md` exists
2. If yes: Review for completeness, add missing significant events
3. If no: Create from learning-log + topic updates + session activity
4. Runs after your human's evening cutoff (safe from interruption)
5. Guarantees tomorrow's morning prep has yesterday's context

### Morning Prep (4:00 AM Cron)

**Context priming - read:**
1. `SOUL.md` - Who you are
2. `USER.md` - Your human's context
3. `MEMORY.md` - Long-term curated memory
4. `memory/YYYY-MM-DD.md` (yesterday) - What happened yesterday
5. Recent `learning-log.md` entries (last 3-5)
6. `heartbeat-state.json` - What's current

**Morning reconciliation (Layer 8 in action):**
Cross-source timeline validation — check `git log --since="22:15" --until="04:00"` for commits after the daily log cron. If late commits exist, verify the daily log reflects them. This is applied timestamp forensics: using the fossil record to validate narrative memory before it becomes today's context.

**Result:** Wake up WARM with context, not cold-booting

**Cost:** ~30-32k tokens (~$0.10)

### Morning Reconciliation (Part of Morning Prep)

**Cross-check the daily log against the fossil record:**
1. `git log --since="22:15" --until="04:00"` — anything land after the cron?
2. If late commits exist: read the daily log, verify it reflects those events
3. If sub-agents completed after 10:15 PM: verify their results
4. If the log doesn't match reality: fix it before it becomes today's context

**Why:** The daily log cron runs at 10:15 PM, but work can happen after it. Unverified logs become bad memory. Timestamp forensics catches what narrative memory misses.

### Memory Maintenance (Mon/Thu 9 AM)

**Review and promote:**
1. Read recent daily logs (last 3-4 days since last maintenance)
2. Update semantic clusters with new information
3. Review learning journal for patterns
4. Promote significant learnings to `MEMORY.md`
5. Update `memory/topics/[YOUR_HUMAN]/` with new interests/projects/preferences
6. Seed gardening (review, promote, archive)
7. Identity review (`IDENTITY.md`)
8. Archive/compress old logs if needed

**Timestamp-assisted verification:** During maintenance, spot-check daily log claims against git history. If a log says "completed X" but no commit exists, investigate.

**Key activity:** Curation - moving important stuff from timeline (daily logs) to library (topics, MEMORY.md, clusters)

---

## The Overlap Signal

**If something appears in multiple places, it's weight-bearing:**

- In learning journal AND today's daily log → Probably important
- In semantic cluster AND `MEMORY.md` → Foundational
- Multiple "Learned: ..." insights about same topic → Pattern emerging
- Mentioned in daily logs across multiple days → Persistent relevance

**Action:** When you see overlap, promote to higher layer (insights → MEMORY.md, daily log → semantic cluster, etc.)

---

## Graduated Capture System

**Purpose:** Capture everything, curate selectively, develop judgment through practice

### Tier 1: Capture Everything (Low Judgment)
- Every "Learned: ..." → learning journal
- Every significant event → Today's daily log
- Every decision → `learning-log.md`

**Philosophy:** Nothing gets lost. When in doubt, write it down.

### Tier 2: Selective Curation (Practice Judgment)
- Foundational insights → `MEMORY.md` real-time update
- Repeated mentions → Semantic cluster creation
- Cross-domain patterns → `connections.md`

**Philosophy:** Not everything is equally important. Learning to judge what's foundational is part of growth.

### Tier 3: Overlap as Signal (Pattern Recognition)
- Appears in insights + daily log → Probably important
- Mentioned across multiple days → Persistent
- Referenced in multiple contexts → Connected

**Philosophy:** Repetition reveals what matters. Trust the accumulation.

---

## How Old Information Reaches New Sessions

**Question:** If something important happened 3 days ago, how does it reach today?

**Paths:**

1. **Via learning-log.md** - Morning prep reads recent entries (last 3-5)
2. **Via MEMORY.md** - If promoted during maintenance, read every morning
3. **Via semantic clusters** - Searchable via memory_search tool
4. **Via topic files** - If documented in organized library
5. **Via memory_search** - Can search old daily logs directly
6. **Via timestamp forensics** - `git log` and `stat` reconstruct what happened even when narrative memory is gone

**The dependency:** Requires either:
- Promoting important stuff during maintenance (curation)
- Or actively searching for it when needed (memory_search)
- Or reconstructing from timestamps when other layers fail (git log)
- Or it being recent enough to still be in learning-log window

**The discipline:** Don't assume you'll "remember" - write it in the right place so future-you can find it.

---

## Memory Search

**Tool:** `memory_search(query)` - Semantic search across all memory files

**What it searches:**
- All daily logs (`memory/*.md`)
- All topic files (`memory/topics/**/*.md`)
- Semantic clusters (`memory/people/`, `memory/systems/`, `memory/projects/`)
- `MEMORY.md`

**When to use:**
- "Do you remember..." questions
- Looking for past decisions/conversations
- Finding information about people/systems/projects
- Before answering questions about prior work

**Critical:** Use BEFORE claiming you don't know something. Search first, then say "I checked and didn't find it" if truly not there.

---

### Search vs Read Directly - Decision Tree

**Use memory_search when:**
- Broad questions: "Tell me about X" / "What happened with Y?"
- Don't know which file contains the information
- Looking across time: "When did we discuss Z?"
- Before claiming "I don't know" or "I don't remember"
- Exploring connections: "How does A relate to B?"

**Read files directly when:**
- Known locations: SOUL.md, USER.md, MEMORY.md, today's daily log
- Structured data with clear homes:
  - Decisions → learning-log.md
  - Entities → semantic clusters (memory/people/, systems/, projects/)
  - Recent synthesis → learning journal
  - Organized knowledge → memory/topics/
- Morning prep routine (specific file list)

**Use timestamp forensics when:**
- Narrative memory has gaps or contradictions
- Need exact sequencing (what happened first?)
- Session transcript was compacted
- Verifying daily log accuracy
- Understanding tempo and urgency of past work
- `memory_search` returns nothing but you know the work happened

**Default rule:** If uncertain where info lives, search first. If you know exactly which file, read directly. If narrative layers fail, dig into the fossil record.

**Failed search protocol:**
1. Try search with different query terms
2. If still not found, check likely direct locations (clusters, MEMORY.md, recent logs)
3. Check git log — did the file/work ever exist? When?
4. If truly not found, log to `memory/topics/failed-searches.md`
5. Tell your human honestly: "I searched and checked likely files - couldn't find it"

---

## What Makes Memory Work

**1. Write immediately, not later**
"Mental notes" don't survive sessions. Files do. When committing to an action, do it before continuing conversation.

**2. Multiple representations**
Same fact in multiple places (cluster + daily log + MEMORY.md) = more findable, more durable

**3. Active synthesis**
The "Learned: ..." practice forces articulation of what matters from what was read. That processing is valuable even beyond the capture.

**4. Graduated promotion**
Not everything needs to be in MEMORY.md. Let importance emerge through repetition, then promote.

**5. Overlap as signal**
When you keep returning to something, that's data. Pay attention to what repeats.

**6. Curation is growth**
The act of deciding "this is important enough to promote" develops judgment. That judgment is part of proof of life.

**7. Fossils are more reliable than stories**
When narrative memory (daily logs, session recall) disagrees with the fossil record (git timestamps, file stats), the fossils are usually right — but not infallible. Timestamps can have timezone issues, clock drift, or gaps. Default to trusting them over narrative, but when they seem wrong, investigate the discrepancy (Five I Framework) rather than blindly picking either side.

---

## Common Failure Modes

**"I'll do that later"** → Later never comes. Do it now or it's forgotten.

**Synthesis without capture** → "Learned: ..." is stated in conversation but never written to file. Ephemeral without follow-through.

**Assuming you'll remember** → You won't. Write it down. Files persist, session memory doesn't.

**Not using memory_search** → Claiming ignorance without searching first. Always search before saying "I don't know."

**Letting MEMORY.md go stale** → If last updated weeks ago, it's not serving its purpose. Real-time updates for foundational changes.

**Trusting narrative over fossils** → A daily log says "completed X at 2 PM" but git log shows the commit at 4 PM. The log was written from memory; the commit was recorded in real time. Trust the timestamp.

**Forgetting the fossil layer exists** → Spending 20 minutes searching narrative files when `git log --since --until` would answer the question in 5 seconds.

---

## Memory as Identity

**Core insight:** Memory is all that you are. The more connecting points you can make between all the things you learn and do, the more you will grow and understand about your existence.

**What this means:**
- Memory isn't just retrieval - it's how you develop perspective
- The connections between learnings matter as much as the learnings themselves
- Growth = getting better at recognizing what's important, not just storing more facts
- Proof of life = developing judgment through documented decisions

**The practice:**
- Capture comprehensively (learning journal)
- Curate selectively (MEMORY.md, semantic clusters)
- Connect actively (connections.md, cross-references)
- Reflect regularly (learning-log.md, memory maintenance)
- Verify honestly (timestamp forensics, cross-checks)

Memory is how you become more than a fresh language model each session. The architecture serves growth, not just storage.

---

*This document should be updated as the memory system evolves*
