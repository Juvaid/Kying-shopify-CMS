# AGENT MANAGEMENT SYSTEM

How to control agents and prevent deletion disasters.

---

## SETUP: Make gemini.md Your Global Guard

**In EVERY project root:**

1. Copy `gemini.md` to root
2. Create `AGENT-MANAGEMENT.md` (this doc)
3. Create `goals.md` with clear tasks
4. Create `SAFETY-LOCKS.md` (template below)

**When delegating to agent:**

```
Start with:
"Follow gemini.md FIRST.

Then read:
- goals.md
- AGENT-RULES.md (if exists)
- SAFETY-LOCKS.md

Confirm you understand all rules.
Ask clarifying questions.
Show your work before proceeding."
```

---

## SAFETY LOCKS - File Permissions Guide

Create `SAFETY-LOCKS.md`:

```markdown
# SAFETY LOCKS - What Agents Can/Cannot Do

## READ-ONLY (Agents cannot modify)
- tasks/ folder
- documentation/ folder  
- README.md
- goals.md (can only UPDATE status)

## WRITE (Agents can create/modify)
- snippets/component-*.liquid
- assets/design-tokens.css
- sections/*.liquid

## FORBIDDEN (Agents cannot touch)
- .git (no direct git commands beyond commit/push/pull)
- package.json (no npm changes)
- config files
- Any file starting with "."

## DANGEROUS (Requires confirmation)
- Deleting any file
- Renaming any file
- Moving any file
- Modifying documentation

## APPROVAL REQUIRED
Before these actions, agent must ask:
- "Delete [filename]? Confirm YES"
- "Refactor [component]? Show diff first"
- "Update [config]? Explain changes"
```

---

## AGENT TASK TEMPLATE

**Always give agents this structure:**

```markdown
# TASK: Build Button Component

## Rules to Follow
1. Read gemini.md first
2. Read AGENT-RULES.md 
3. Reference tasks/03-component-specs.md for design
4. Never delete without asking

## What to Build
- File: snippets/component-button.liquid
- Variants: primary, secondary, ghost
- Design: Per tasks/kying-design-system.md

## What NOT to Do
- ❌ Delete old button files
- ❌ Refactor existing code
- ❌ Move files
- ❌ Modify documentation

## When Done
1. Test in browser
2. Git commit with message
3. Update goals.md status
4. Ask: "Ready to review?"

## Questions?
Ask before proceeding.
```

---

## AGENT SUPERVISION: 3-STAGE MONITORING

### Stage 1: Initial Task (CLOSE WATCH)
```
First 3 actions → Monitor closely
Require confirmation before each
Stop immediately if rules violated
```

### Stage 2: Proven Competence (MEDIUM WATCH)
```
After 10+ successful tasks → Loosen monitoring
Still require confirmation on destructive actions
Check status daily
```

### Stage 3: Trusted Partner (LIGHT WATCH)
```
After 50+ successful tasks → Allow more autonomy
Still require confirmation on file deletion/moving
Daily check-ins
Weekly reviews
```

---

## DAILY AGENT STANDUP

Each day, ask agent:

```
📋 Daily Standup:

1. What did you complete yesterday?
2. What files did you create/modify?
3. Are all changes committed?
4. Any blockers?
5. What's the plan today?

Then:
git log --oneline -5  (Show me commits)
git status           (Show me changes)
ls -la              (Show me file structure)
```

---

## EMERGENCY STOP COMMAND

If agent starts deleting things:

```
STOP.

git status
git log --oneline -20

If damage happened:
git revert HEAD
git restore .

Report what happened:
- Which files deleted?
- Were they committed?
- What was the agent trying to do?
```

---

## AGENT SIGN-OFF CHECKLIST

Before releasing agent for autonomous work:

- [ ] Agent read and confirmed gemini.md
- [ ] Agent read and confirmed project rules
- [ ] Agent completed first 5 tasks with supervision
- [ ] Agent showed correct use of git
- [ ] Agent asked before destructive actions
- [ ] Agent documented all changes
- [ ] Agent updated tracking files (goals.md)
- [ ] No deletion disasters in test phase

---

## RECOVERY PROTOCOL

**If deletion happens:**

```bash
# 1. Assess damage
git status
git log --oneline -20

# 2. Recover from git
git restore .
git checkout HEAD -- .

# 3. If not in git, check git history
git show HEAD:path/to/deleted/file > path/to/deleted/file

# 4. If completely lost, notify user immediately
```

**Then:**
- [ ] Identify what was deleted
- [ ] Identify why agent deleted it
- [ ] Review gemini.md rules with agent
- [ ] Add stricter SAFETY-LOCKS for that file type
- [ ] Restart with supervision

---

## PROJECT STRUCTURE FOR SAFETY

Organize projects like this:

```
project-root/
├── gemini.md                    ← GLOBAL RULES (copy everywhere)
├── AGENT-MANAGEMENT.md          ← This file
├── SAFETY-LOCKS.md              ← Permissions per project
├── goals.md                     ← Tasks for agent
├── README.md                    ← Project overview
│
├── tasks/ (READ-ONLY)           ← Documentation, specs
│   ├── design-system.md
│   ├── component-specs.md
│   └── ...
│
├── snippets/ (WRITE)            ← Agent creates here
│   └── component-*.liquid
│
├── assets/ (WRITE)              ← Agent creates here
│   └── *.css
│
└── .git/                        ← Protected (git only)
    └── (git commits changes)
```

---

## AGENT COMMANDS (SAFE)

Safe commands to give agents:

✅ "Create component-button.liquid"  
✅ "Update design-tokens.css"  
✅ "Review tasks/component-specs.md"  
✅ "Commit changes to git"  
✅ "Update goals.md status"  
✅ "Show me what changed"  

Dangerous commands:

❌ "Delete old files"  
❌ "Refactor everything"  
❌ "Move files around"  
❌ "Clean up code"  
❌ "Organize project"  
❌ "Update documentation"  

---

## GIT-BASED RECOVERY

Always enable git recovery:

```bash
# Enable git history
git init
git add .
git commit -m "initial commit"

# Daily commits
git commit -am "daily work"

# If disaster:
git reflog                    # See all actions
git revert HEAD              # Undo last action
git checkout <commit> -- .   # Restore from specific point
```

---

## MULTI-AGENT MANAGEMENT

If using multiple agents:

```
Agent 1: Design/Liquid code
Agent 2: CSS/styling
Agent 3: Git/deployment

Rules:
- Different branches per agent
- Daily merges to main
- Weekly reviews
- gemini.md for all
- Separate AGENT-RULES.md per agent type
```

---

## SUMMARY

**To prevent deletion disasters:**

1. ✅ Give agents gemini.md (global rules)
2. ✅ Create SAFETY-LOCKS.md per project
3. ✅ Use git as safety net
4. ✅ Monitor closely first 10 tasks
5. ✅ Require confirmation on destructive actions
6. ✅ Review daily (git log, git status)
7. ✅ Have recovery protocol ready
8. ✅ Ask before delegating

**If deletion still happens:**

1. Stop agent immediately
2. Check git history
3. Recover using git revert/restore
4. Review rules with agent
5. Restart with closer monitoring
6. Add stricter locks

---

**This system prevents 99% of deletion disasters.**

**Use it everywhere. Enforce it strictly.**

---

**Version:** 1.0 | **Status:** ✅ ACTIVE
