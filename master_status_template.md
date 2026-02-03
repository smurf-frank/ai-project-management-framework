# Master Status Template

> **Purpose**: This is the **living document** that tracks your project's current state. Update this regularly (ideally at the end of each work session) so any AI can pick up exactly where you left off.

---

## 🎯 Current Focus

### Active Sprint / Phase
**Phase Name**: [e.g., "MVP Development - Week 3"]  
**Dates**: [Start] → [End]

### This Week's Priority
> The #1 thing you're trying to accomplish right now

**Priority**: [e.g., "Implement user authentication and session management"]

### Status: [🟢 On Track | 🟡 At Risk | 🔴 Blocked]

---

## 📊 Progress Overview

### Completed Milestones
- ✅ **[Milestone 1]** (Completed: YYYY-MM-DD)
  - Brief description of what was achieved
- ✅ **[Milestone 2]** (Completed: YYYY-MM-DD)
  - Brief description

### In Progress
- 🔄 **[Current Work Item 1]** (Started: YYYY-MM-DD)
  - Status: [e.g., 60% complete, blocked on X, waiting for review]
- 🔄 **[Current Work Item 2]** (Started: YYYY-MM-DD)
  - Status: [e.g., Design approved, starting implementation]

### Upcoming (Next 3 Work Items)
1. **[Next Item 1]**: Brief description
2. **[Next Item 2]**: Brief description
3. **[Next Item 3]**: Brief description

---

## 🧠 Key Decisions Log

> Track important decisions to prevent re-litigating them later

| Date | Decision | Rationale | Alternatives Considered |
|------|----------|-----------|-------------------------|
| YYYY-MM-DD | [Decision summary] | [Why this choice] | [What else was considered] |
| YYYY-MM-DD | Example: "Use PostgreSQL over MongoDB" | "Need strong ACID guarantees for financial data" | "MongoDB (too flexible), SQLite (scaling concerns)" |

---

## 🔧 Technical Status

### Recent Changes
> Major code changes, refactors, or technical decisions in the last 1-2 weeks

- **[Date]**: [Change description]
  - Files affected: [List key files or modules]
  - Reason: [Why this was needed]

### Current Architecture State
> Quick snapshot of where the codebase is now

- **Frontend**: [Status, e.g., "Login/signup flows complete, dashboard 50% done"]
- **Backend**: [Status, e.g., "Auth API complete, data models defined"]
- **Database**: [Status, e.g., "Schema v2 deployed, migrations working"]
- **Tests**: [Status, e.g., "Unit tests at 40% coverage, E2E tests pending"]

### Known Issues / Tech Debt
> Things that need fixing but aren't blocking current work

1. **[Issue 1]**: [Description]
   - **Impact**: [Low | Medium | High]
   - **Tracking**: [Issue #, notes]

2. **[Issue 2]**: [Description]

---

## 🚧 Blockers & Challenges

### Active Blockers
> Things preventing progress RIGHT NOW

- **[Blocker 1]**: [Description]
  - **Blocked Since**: YYYY-MM-DD
  - **Action Needed**: [What needs to happen to unblock]
  - **Owner**: [Who's responsible]

### Recent Challenges Overcome
> For AI context: problems you solved recently

- **[Challenge]**: How it was resolved
- **[Challenge]**: How it was resolved

---

## 💬 Open Questions

> Things you're still figuring out or need to decide

1. **[Question 1]**: [Context and why it matters]
   - **Options**: A) [Option], B) [Option]
   - **Decision by**: [Date or "TBD"]

2. **[Question 2]**: [Context]

---

## 📋 Context for Next Session

### Where You Left Off
> End-of-session brain dump: what you were in the middle of

**Last Worked On**: YYYY-MM-DD HH:MM

**Status**: [e.g., "Was implementing the search feature, got the backend working but frontend input validation needs work"]

**Files Currently Modified**:
- `path/to/file1.js` - [Brief note on changes]
- `path/to/file2.py` - [Brief note on changes]

### Next Steps (For Resuming)
> What should happen in the very next work session

1. **[Immediate next action]**: [Details]
2. **[Follow-up action]**: [Details]
3. **[Test/validation needed]**: [Details]

### Mental Notes / Reminders
> Things to keep in mind or not forget

- 💡 **[Insight 1]**: [e.g., "User feedback suggests we should prioritize mobile UI"]
- ⚠️ **[Warning 1]**: [e.g., "Don't refactor auth until after release—too risky"]
- 📌 **[Reminder 1]**: [e.g., "Schedule demo with stakeholder by Friday"]

---

## 🎯 Metrics & KPIs

### Key Metrics (Current Values)
> If you're tracking quantitative progress

| Metric | Current | Target | Trend |
|--------|---------|---------|-------|
| [Metric 1] | [Value] | [Goal] | 📈/📉/➡️ |
| Example: Test Coverage | 42% | 80% | 📈 |
| Example: API Response Time | 180ms | <200ms | ➡️ |

---

## 📅 Timeline Tracking

### Original Plan vs. Reality

| Milestone | Planned Date | Actual/Estimated | Variance |
|-----------|--------------|------------------|----------|
| [Milestone 1] | YYYY-MM-DD | YYYY-MM-DD | On time / +2 days |
| [Milestone 2] | YYYY-MM-DD | YYYY-MM-DD | -1 week (early!) |

---

## 🔄 Recent AI Sessions Summary

> Track what you and the AI worked on in recent sessions (prevents repeated work)

### Session [Date]
- **Objective**: [What you asked the AI to help with]
- **Outcome**: [What got done]
- **Files Modified**: [List]
- **Follow-up Needed**: [Any loose ends]

### Session [Date]
- **Objective**: 
- **Outcome**:

---

## 📚 Related Documents

> Quick links to other project files

- **[Project Bible]**: `project_bible.md` (Read this first for static context)
- **[Architecture Docs]**: `docs/architecture.md`
- **[API Documentation]**: `docs/api.md`
- **[Meeting Notes]**: `notes/[date].md`

---

## 🛠️ Workflow Notes

### Current Development Workflow
> How you're actually working day-to-day

1. **Planning**: [Process, e.g., "Weekly planning on Mondays"]
2. **Implementation**: [Process, e.g., "Feature branches, PR review by AI"]
3. **Testing**: [Process, e.g., "Manual testing + automated unit tests"]
4. **Deployment**: [Process, e.g., "Push to staging, then prod on Fridays"]

### Tools in Active Use
- **[Tool 1]**: [Purpose, e.g., "VS Code - primary editor"]
- **[Tool 2]**: [Purpose, e.g., "Linear - issue tracking"]
- **[Tool 3]**: [Purpose, e.g., "Vercel - deployment"]

---

## 📝 Update Log

> Track when this status doc was last updated

| Date | Updated By | Summary of Changes |
|------|------------|-------------------|
| YYYY-MM-DD | [Your name / AI] | [What changed in this update] |
| YYYY-MM-DD | Example: Frank | Added blocker for payment API integration |

---

## 💡 How to Use This Template

1. **Update after EVERY work session** (even 30 min sessions)
2. **Start each AI session by sharing this** alongside the Project Bible
3. **Keep "Context for Next Session" fresh** - future you will thank past you
4. **Archive old sections** when they become irrelevant (move to a `history/` folder)
5. **Be honest about status** - helps AI give better advice

---

## 🧠 AI Session Starter Template

> Copy this into a new AI chat to quickly restore context:

```
I'm resuming work on [PROJECT NAME]. Please read these two documents to get up to speed:

1. project_bible.md - Static project context
2. master_status.md - Current status and where I left off

After reading, let's focus on: [YOUR IMMEDIATE GOAL]
```
