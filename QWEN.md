# Personal AI Employee Hackathon 0 - Project Context

## Project Overview

This is a **hackathon project** for building a "Digital FTE" (Full-Time Equivalent) - an autonomous AI employee that manages personal and business affairs 24/7. The project uses a **local-first, agent-driven architecture** with Claude Code as the reasoning engine and Obsidian as the knowledge management dashboard.

### Core Architecture

| Layer | Component | Purpose |
|-------|-----------|---------|
| **Brain** | Claude Code | Reasoning engine for decision-making |
| **Memory/GUI** | Obsidian (Markdown) | Dashboard, long-term memory, local data storage |
| **Senses (Watchers)** | Python scripts | Monitor Gmail, WhatsApp, filesystems to trigger AI actions |
| **Hands (MCP)** | Model Context Protocol servers | External actions (email, browser automation, payments) |
| **Persistence** | Ralph Wiggum Loop | Stop hook pattern for autonomous multi-step task completion |

### Key Concepts

- **Watcher Pattern**: Lightweight Python scripts run continuously, monitoring inputs and creating `.md` files in `/Needs_Action` folder
- **Human-in-the-Loop (HITL)**: Sensitive actions require approval via file movement (`/Pending_Approval` → `/Approved`)
- **Ralph Wiggum Loop**: A Stop hook that keeps Claude iterating until tasks are complete
- **Business Handover**: Autonomous weekly audits generating "Monday Morning CEO Briefing"

## Project Structure

```
Yt-persnol-Employe-Hackathon-0/
├── Personal AI Employee Hackathon 0_*.md    # Main hackathon blueprint (1201 lines)
├── skills-lock.json                          # Skill dependencies registry
├── .qwen/skills/
│   └── browsing-with-playwright/             # Browser automation skill
│       ├── SKILL.md                          # Skill documentation
│       ├── references/playwright-tools.md    # 22 MCP tools reference
│       └── scripts/
│           ├── mcp-client.py                 # Universal MCP client (HTTP + stdio)
│           ├── start-server.sh               # Start Playwright MCP server
│           ├── stop-server.sh                # Stop server gracefully
│           └── verify.py                     # Server health check
└── QWEN.md                                   # This file
```

## Available Skills

### browsing-with-playwright

Browser automation via Playwright MCP server for web scraping, form submission, UI testing, and any browser interaction.

**Server Management:**
```bash
# Start server (Windows: use WSL or Git Bash)
bash .qwen/skills/browsing-with-playwright/scripts/start-server.sh

# Or manually
npx @playwright/mcp@latest --port 8808 --shared-browser-context &

# Stop server
bash .qwen/skills/browsing-with-playwright/scripts/stop-server.sh

# Verify server is running
python .qwen/skills/browsing-with-playwright/scripts/verify.py
```

**Key Tools Available:**
- `browser_navigate` - Navigate to URL
- `browser_snapshot` - Get accessibility snapshot (element refs)
- `browser_click`, `browser_type`, `browser_fill_form` - Interact with elements
- `browser_take_screenshot` - Capture screenshots
- `browser_evaluate` - Execute JavaScript
- `browser_run_code` - Run complex Playwright code snippets
- `browser_wait_for` - Wait for text/time/conditions
- `browser_close` - Close browser

**Usage Pattern:**
```bash
# Call via mcp-client.py
python scripts/mcp-client.py call -u http://localhost:8808 \
  -t browser_navigate -p '{"url": "https://example.com"}'
```

## Hackathon Tiers

| Tier | Requirements | Estimated Time |
|------|--------------|----------------|
| **Bronze** | Obsidian dashboard, 1 watcher, Claude reading/writing to vault | 8-12 hours |
| **Silver** | 2+ watchers, MCP server, HITL workflow, scheduling | 20-30 hours |
| **Gold** | Full integration, Odoo accounting, social media MCPs, Ralph Wiggum loop | 40+ hours |
| **Platinum** | Cloud deployment, Cloud/Local specialization, synced vault | 60+ hours |

## Obsidian Vault Structure (Recommended)

```
AI_Employee_Vault/
├── Dashboard.md                  # Real-time summary
├── Company_Handbook.md           # Rules of engagement
├── Business_Goals.md             # Q1 objectives, metrics
├── Inbox/                        # Raw incoming items
├── Needs_Action/                 # Pending tasks (.md files)
├── In_Progress/<agent>/          # Claimed tasks (claim-by-move rule)
├── Pending_Approval/             # HITL approval requests
├── Approved/                     # Approved actions (triggers execution)
├── Done/                         # Completed tasks
├── Plans/                        # Generated plans with checkboxes
├── Accounting/                   # Bank transactions, subscriptions
└── Briefings/                    # CEO briefings (generated)
```

## Development Patterns

### Watcher Template (Python)
```python
from pathlib import Path
from abc import ABC, abstractmethod
import time

class BaseWatcher(ABC):
    def __init__(self, vault_path: str, check_interval: int = 60):
        self.vault_path = Path(vault_path)
        self.needs_action = self.vault_path / 'Needs_Action'
        self.check_interval = check_interval

    @abstractmethod
    def check_for_updates(self) -> list:
        pass

    @abstractmethod
    def create_action_file(self, item) -> Path:
        pass

    def run(self):
        while True:
            items = self.check_for_updates()
            for item in items:
                self.create_action_file(item)
            time.sleep(self.check_interval)
```

### Approval Request Schema
```markdown
---
type: approval_request
action: payment
amount: 500.00
recipient: Client A
status: pending
---

## Payment Details
- Amount: $500.00
- To: Client A

## To Approve
Move this file to /Approved folder.
```

## Key Commands & Operations

### Starting the AI Employee Loop
```bash
# Ralph Wiggum loop for autonomous task completion
/ralph-loop "Process all files in /Needs_Action, move to /Done when complete" \
  --completion-promise "TASK_COMPLETE" \
  --max-iterations 10
```

### MCP Server Configuration
```json
// ~/.config/claude-code/mcp.json
{
  "servers": [
    {
      "name": "email",
      "command": "node",
      "args": ["/path/to/email-mcp/index.js"]
    },
    {
      "name": "browser",
      "command": "npx",
      "args": ["@anthropic/browser-mcp"],
      "env": { "HEADLESS": "true" }
    }
  ]
}
```

## Prerequisites

| Component | Version | Purpose |
|-----------|---------|---------|
| Claude Code | Active subscription | Primary reasoning engine |
| Obsidian | v1.10.6+ | Knowledge base & dashboard |
| Python | 3.13+ | Watcher scripts, orchestration |
| Node.js | v24+ LTS | MCP servers |
| GitHub Desktop | Latest | Version control for vault |

## Research Meetings

- **When**: Wednesdays at 10:00 PM (Zoom)
- **First Meeting**: January 7th, 2026
- **Zoom**: https://us06web.zoom.us/j/87188707642?pwd=a9XloCsinvn1JzICbPc2YGUvWTbOTr.1
- **Recording**: https://www.youtube.com/@panaversity

## Important Files to Reference

1. **Main Blueprint**: `Personal AI Employee Hackathon 0_ Building Autonomous FTEs in 2026.md`
   - Complete architectural specification
   - Watcher implementation examples
   - CEO Briefing templates
   - MCP server configurations

2. **Skill Documentation**: `.qwen/skills/browsing-with-playwright/SKILL.md`
   - Server lifecycle management
   - Tool usage examples
   - Troubleshooting guide

3. **Tool Reference**: `.qwen/skills/browsing-with-playwright/references/playwright-tools.md`
   - Complete 22-tool API reference
   - Parameter schemas for each tool

## Security Considerations

- **Vault Sync**: Only sync markdown/state files; never sync secrets (.env, tokens, WhatsApp sessions)
- **Cloud/Local Split** (Platinum tier):
  - Cloud owns: Email drafts, social post drafts (draft-only)
  - Local owns: Approvals, WhatsApp session, payments/banking, final send/post actions

## Common Workflows

### Form Submission Workflow
1. Navigate to page (`browser_navigate`)
2. Get snapshot to find element refs (`browser_snapshot`)
3. Fill form fields using refs (`browser_fill_form` or `browser_type`)
4. Click submit (`browser_click`)
5. Wait for confirmation (`browser_wait_for`)
6. Screenshot result (`browser_take_screenshot`)

### Data Extraction Workflow
1. Navigate to page
2. Get snapshot (contains text content)
3. Use `browser_evaluate` for complex extraction
4. Process results

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Playwright server not running | `bash scripts/stop-server.sh && bash scripts/start-server.sh` |
| Element not found | Run `browser_snapshot` first to get current refs |
| Click fails | Try `browser_hover` first, then click |
| Form not submitting | Use `"submit": true` with `browser_type` |
| Verification fails | Check `pgrep -f "@playwright/mcp"` for process |
