---
name: process-needs-action
description: |
  Process pending tasks from the Needs_Action folder. This skill reads task files,
  applies Company Handbook rules, creates action plans, and executes or requests approval.
  Use when there are files in /Needs_Action that require processing.
---

# Process Needs Action Skill

This skill processes pending tasks from the Obsidian vault's Needs_Action folder.

## Usage

```bash
# In Qwen Code, pointed at your vault
/process-needs-action

# Or prompt Qwen with:
"Process all files in the Needs_Action folder according to Company Handbook rules"
```

## Workflow

1. **Read** all `.md` files in `/Needs_Action`
2. **Review** Company_Handbook.md for rules of engagement
3. **Analyze** each task to determine required actions
4. **Create** a Plan.md file with checkboxes for each task
5. **Execute** actions that are within auto-approve thresholds
6. **Request approval** for actions requiring human review
7. **Move** completed tasks to `/Done`
8. **Update** Dashboard.md with activity

## Auto-Approve Thresholds

| Action Type | Auto-Approve | Requires Approval |
|-------------|--------------|-------------------|
| File processing | Yes | Always |
| Email replies to known contacts | Yes | New contacts, bulk |
| Payments | Never | All payments |
| Invoice generation | <$100 | >$100 or new client |
| Social media posts | Scheduled only | Replies, DMs |

## Example Plan Template

```markdown
---
type: plan
created: 2026-03-02T10:00:00Z
status: in_progress
task_file: FILE_20260302_100000_example.md
---

# Plan: Process File Drop

## Objective
Process the dropped file according to Company Handbook rules.

## Steps
- [x] Read file content
- [x] Identify task type
- [ ] Determine required action
- [ ] Execute action or create approval request
- [ ] Move to Done when complete

## Notes
<!-- AI will populate this -->

## Approval Required
<!-- AI will populate if needed -->
```

## Approval Request Template

```markdown
---
type: approval_request
action: [action_type]
created: 2026-03-02T10:00:00Z
expires: 2026-03-03T10:00:00Z
status: pending
---

# Approval Required

## Action Details
- **Action**: [Description]
- **Reason**: [Why approval is needed]

## To Approve
Move this file to `/Approved` folder.

## To Reject
Move this file to `/Rejected` folder with reason.
```

## Error Handling

1. **Retry**: Up to 3 times with exponential backoff
2. **Log**: All errors to `/Logs/YYYY-MM-DD.md`
3. **Alert**: Create error file if still failing
4. **Escalate**: Move to human review if needed

## Related Files

- [[../Dashboard]] - Main dashboard
- [[../Company_Handbook]] - Rules of engagement
- [[../Business_Goals]] - Current objectives
- [[../Plans]] - Generated plans
- [[../Logs]] - Activity logs
