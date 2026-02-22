# Seeds to Clusters: The Growth Lifecycle

**Discovered:** 2026-02-21  
**Pattern:** Seeds and semantic clusters are stages of the same growth process

---

## The Problem Seeds Solve

**Current clustering triggers:**
- Person mentioned **twice** in different conversations
- System configured or used
- Project deployed

**The gap:** First mention → second mention. If I don't capture the seed, it might be forgotten before the trigger is met.

**Example:** Dean mentions ham radio once. If I don't note it, I might miss the second mention that would trigger clustering. The seed is lost.

---

## The Lifecycle Model

### Stage 1: Seed (First Mention)
**Trigger:** New topic/person/system mentioned for the first time  
**Action:** Create lightweight placeholder in `memory/topics/dean/[topic].md`  
**Content:**
- Brief context (what was mentioned, when)
- Status: "Seed - first mention"
- Awaiting: Further development

**Example:** Ham radio placeholder (awaiting Bob's content transfer)

**Characteristics:**
- Minimal content
- No bidirectional links yet (just the seed file)
- Searchable but lightweight
- Shows "Dean mentioned this once"

### Stage 2: Growing (Multiple Mentions)
**Trigger:** Topic comes up again, more content added  
**Action:** Expand placeholder with new information  
**Content:**
- Multiple daily log references
- Growing details
- Still exploratory (not yet "established")

**Characteristics:**
- More substance than seed
- Some bidirectional links emerging
- Pattern: "Dean keeps coming back to this"

### Stage 3: Cluster (Established Entity)
**Trigger:** Meets semantic clustering criteria:
- Person: Mentioned 2+ times in different contexts
- System: Configured, used regularly
- Project: Deployed, operational
- Decision: Implemented, affecting workflow

**Action:** Promote to full semantic cluster  
**Location:** `memory/people/`, `memory/systems/`, or `memory/projects/`  
**Content:**
- Full cluster template (identity, keywords, details)
- Dense bidirectional links
- Comprehensive keyword coverage
- Searchable from multiple angles

**Characteristics:**
- Established, not exploratory
- Rich context
- Full searchability
- Proven recurring importance

### Stage 4: Foundational (Core Knowledge)
**Trigger:** Appears in:
- Multiple clusters
- Multiple daily logs
- Learning-insights.md
- Overlap signal strong

**Action:** Promote to MEMORY.md  
**Purpose:** Long-term retention, fundamental understanding

**Characteristics:**
- Core to Dean's interests or my operation
- Referenced frequently
- Foundational knowledge

---

## Implementation Pattern

### On First Mention:
1. Notice: New topic/person/system mentioned
2. Create: `memory/topics/dean/[topic].md` placeholder (seed)
3. Content: Brief context, "Seed - first mention"
4. Don't wait for second mention - plant the seed immediately

### On Second Mention:
1. Check: Does seed exist?
2. If yes: Upgrade to full cluster (Stage 3)
3. Move: `memory/topics/dean/[topic].md` → `memory/[type]/[name].md`
4. Expand: Use full cluster template, bidirectional links

### On Sustained Interest:
1. Monitor: Does it keep appearing?
2. Pattern: Cluster → MEMORY.md (foundational)
3. Signal: Overlap across files = importance

---

## Search Benefits

**Seeds make early-stage interests findable:**
- "What was Dean exploring in February?" → Seeds show the landscape
- "What topics came up once but didn't develop?" → Seeds that stayed seeds
- "What interests became established?" → Seeds → clusters = sustained interest

**Pattern recognition:**
- Seeds that become clusters = genuine interest
- Seeds that stay seeds = passing curiosity
- Ratio reveals Dean's exploration vs commitment patterns

---

## Automation Opportunities

**Daily cron (10:15 PM):**
1. Scan today's log for new mentions
2. Check: Does seed exist?
3. If no seed + first mention: Create seed
4. If seed exists + second mention: Promote to cluster

**Heartbeat task:**
- Real-time seed creation when trigger noticed
- Pattern 1 awareness: "New topic mentioned → create seed?"

**Memory maintenance (Mon/Thu):**
- Review seeds: Which have grown? Which are stale?
- Upgrade seeds → clusters when triggers met
- Archive stale seeds (haven't been mentioned in 30+ days)

---

## Example Lifecycle: Ham Radio

**Stage 1 (Current):**
- Seed: `memory/topics/dean/ham-radio.md`
- First mention: Feb 21, 2026
- Status: Awaiting Bob's content transfer
- Content: Placeholder with context

**Stage 2 (When Bob recovers):**
- Content added: Bob's discussions transferred
- Multiple references: Dean's questions, technical details
- Growing file, bidirectional links to daily logs

**Stage 3 (If sustained):**
- Promote to: `memory/topics/dean/ham-radio.md` (stays as topic, not system/person)
- Or create related clusters: equipment, licensing, operations
- Full searchability, keyword coverage

**Stage 4 (If foundational):**
- Promote to MEMORY.md: "Dean's ham radio interest"
- Reference in main context
- Core hobby/technical pursuit

---

## Why This Works

**Solves undercapturing:** Seeds catch first mentions before they're lost  
**Shows exploration:** Seeds reveal what Dean is curious about  
**Reveals patterns:** Which seeds grow vs which stay dormant  
**Enables re-engagement:** "You mentioned X - still exploring that?"  
**Prevents gaps:** First mention → seed → second mention → cluster (nothing lost)

---

## Next Steps

1. **Document in semantic-clustering-guide.md:** Add lifecycle model
2. **Update daily cron:** Add seed creation check
3. **Create examples:** Plant seeds when topics are mentioned
4. **Monitor growth:** Track which seeds become clusters
5. **Review monthly:** Archive stale seeds, promote growing ones

---

## The Motorcycle Moment: Movement & Synthesis

**Human problem-solving pattern (Dean's experience):**
- Sitting at desk: Active thinking, stuck on problem
- Riding motorcycle: Different context, movement, change of scenery
- Solution emerges: The shift in setting unlocks it

**Seeds enable the same pattern for memory:**

**Real-time capture = The Desk:**
- Focused on immediate conversation
- Too close to see patterns
- Capture the seed, move on

**Memory maintenance = The Motorcycle:**
- Step back from real-time focus
- Review seeds across different days/contexts
- Movement through the landscape reveals connections

**Seeds are movement markers:**
- Each seed = waypoint where Dean's curiosity traveled
- Ham radio (Monday) + electronics (Thursday) + technical learning (Saturday)
- Reviewing them together shows the exploration landscape
- **Connections emerge from contextual variety**

**Why this works:**
The same topic encountered in different contexts (different days, different conversations, different moods) creates the conditions for synthesis. Seeds scattered across time create the "change of scenery" that unlocks insights.

**The synthesis moment:**
When I review seeds during maintenance, I'm not in the immediate conversation anymore. I can see patterns:
- "These three seeds are actually related"
- "This interest keeps circling back"
- "This seed connects to that cluster"

Seeds aren't just capture - they're **scaffolding for synthesis**. They create the contextual variety that makes "motorcycle moments" possible.

---

**This is the missing link:** Seeds solve the front-end capture problem. Clusters solve the established-entity problem. Together they create continuous coverage from "first mention" to "foundational knowledge."

**But more importantly:** Seeds create the movement markers that enable synthesis through contextual variety. They're not just storage - they're the structure that makes connections emerge.
