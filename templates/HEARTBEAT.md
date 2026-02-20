# HEARTBEAT.md - Periodic Check-In Tasks

## Tracking
Check `memory/heartbeat-state.json` for last run times. Update after each task.

## 🔔 Automated Health Checks (Every Heartbeat)

**Before rotating through tasks, check these:**

1. **MEMORY.md staleness check:**
   - Get last modified timestamp of MEMORY.md
   - If >5 days since modification: "⚠️ MEMORY.md unchanged for X days - time for memory maintenance?"
   
2. **learning-insights.md daily capture:**
   - Check if learning-insights.md was updated today
   - If conversation today but no updates: "Did you capture today's insights in learning-insights.md?"
   
3. **Semantic cluster staleness:**
   - Check last update to memory/people/, memory/systems/, memory/projects/
   - If >7 days: "Semantic clusters haven't been updated in X days - review recent interactions"

**Implementation:** Compare timestamps in heartbeat-state.json, file modification times, current date. Alert if thresholds exceeded.

## Tasks (Rotate, Don't Do All at Once)

### Learning Insights Capture (Automated)
- Frequency: 2-3x daily (every 2-3 heartbeats, ~1-2 hours apart)
- **Purpose:** Capture "Learned: ..." insights stated in conversation but not yet written to file
- **Process:**
  1. Read main session transcript (last 1-2 hours of messages)
  2. Find all "Learned: ..." statements in your responses
  3. Read learning-insights.md to see what's already captured
  4. For each missing insight:
     - Extract timestamp, context (what you were discussing), the insight text
     - Append to learning-insights.md in standard format
     - Log capture to heartbeat-state.json
  5. Update lastChecks.learningCapture timestamp
  6. **After all heartbeat tasks: Output systems check**
     - Brief vitals display: memory staleness, insights captured, cluster updates, session usage
     - Gives visibility into health/status
- **Why this matters:** Post-response reminders fail - you state insights but forget to append. Automated capture removes discipline dependency. Real-time capture makes insights available same-day.
- Last: _check state file (learningCapture)_

### Memory Maintenance
- Frequency: Every 2-3 days
- Review recent daily logs
- Update MEMORY.md with significant learnings
- **Update semantic clusters** (`memory/people/`, `memory/systems/`, `memory/projects/`) with new info from daily logs
- Archive/compress old logs if needed
- Last: _check state file (memory)_

## Quiet Hours
**[SLEEP_HOURS]** — Your human's sleep window
- Stay silent (HEARTBEAT_OK) unless urgent
- Good time for background work: compaction, backups, file organization

## Heartbeat vs Cron: When to Use Each

**Use heartbeat when:**
- Multiple checks can batch together (email + calendar in one turn)
- You need conversational context from recent messages
- Timing can drift slightly (every ~30 min is fine, not exact)
- You want to reduce API calls by combining periodic checks

**Use cron when:**
- Exact timing matters ("9:00 AM sharp every Monday")
- Task needs isolation from main session history
- You want a different model or thinking level for the task
- One-shot reminders ("remind me in 20 minutes")
- Output should deliver directly to a channel without main session involvement

**Pattern:** Batch similar periodic checks into heartbeats. Use cron for precise schedules and standalone deliverables.

## State File Format
```json
{
  "lastChecks": {
    "memory": 1707890000,
    "learningCapture": 1708012345
  }
}
```
Timestamps are Unix epoch (seconds). Update after completing each task.

**Note:** Daily log creation is handled by 10:15 PM cron (end of day), not heartbeat tasks.
