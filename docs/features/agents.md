# Agents: the ranked fleet

Real work (research, code, builds, renders, system administration) is done by background Claude agents that OSWIN
dispatches, tracks and reports on, while the conversation stays free. The fleet is where cost and risk are controlled,
so the controls are built into how an agent is created rather than left to its prompt.

![Rank ladder](../../media/diagrams/agent-fleet.png)

## Ranks encode cost and risk

Every agent has a **rank**: a role with a tier, a model class and a risk class. In the neutral theme the ranks are
named for their jobs (the personal theme names them differently; the role ids underneath never change, see
[Theming](theming.md)).

| Rank | Tier | Used for |
|---|---|---|
| Runner | 0 | menial chores on the cheapest model |
| Analyst | 1 | single-pass research, measuring, analysis, planning |
| Engineer | 1 | ordinary fixes |
| Researcher | 2 | deep, multi-agent research |
| Designer | 2 | art, 3D and renders |
| Data Engineer | 3 | hard data processing |
| Security | 3 | security review |
| Red Team | 3 | offensive security, authorized scope only |
| Staff Engineer | 4 | heavy or delicate builds |
| Research Lead, Security Lead, Engineering Lead | 5 | run a large job in their own branch and split it among lower ranks |
| Principal | 5 | the heaviest work; the strongest model is enforced |
| Health | lane | the sleep pipeline's own lane, outside the ladder |

## Branches

The ranks used to be a single ladder. They now form **three branches (research, security, technical), each under a
lead**, so what an agent may start depends on its line of work as well as its height.

- Only the front desk or a Principal can start a lead. Everyone else starts only lower ranks in their own branch, plus
  the shared ones (Designer, Runner).
- An Engineering Lead may also ask for a security review of what it built.
- Among agents, only the Security Lead can start Red Team work, and only when the brief names an authorized scope. (The
  weekly audit is the exception: its helpers are fixed in a sealed job spec the owner confirmed.)
- A tree of agents is at most four levels deep, with at most eight running at once.

## Rules the dispatcher enforces

- **Helper ceiling.** An agent may only start helpers ranked strictly below itself and inside its branch (the one
  exception is a Principal starting a lead). Depth and tree size are capped; a refusal says why.
- **Model routing.** Each rank maps to a model class, heavy ranks are pinned to the strongest model, and a routing
  audit flags any job that ran on the wrong one. **Turbo** runs the same rank on a stronger model when the owner asks,
  and the avatar marks it.
- **Pinned versions, one retry.** The exact model versions are set in one place. If a security job stops on an API error
  or refusal, it is retried once on the previous model version, under the same job.
- **Isolation.** Agents never edit the live system. Every code change happens in its own git worktree on a branch,
  with tests run before merge and a pull request opened; agents merge their own ordinary PRs after tests, while the
  machinery's own guard rails wait for the owner (see [Approvals](approvals.md)).
- **A guard in auto mode** refuses reads of closed stores (private data, health data, credentials) even inside a
  confirmed plan, and was itself reviewed for false positives so it does not break legitimate work.

## Jobs that outlive the conversation

- **Detached server jobs.** Anything above a single-pass research task runs as its own service unit on the server, so
  it keeps working if the conversation ends or the brain restarts; the brain re-attaches and relays the report.
  Children are dispatched the same way, with the parent link recorded.
- **Milestones.** Agents report numbered progress steps ("step 2 of 4"), which drive the progress bars on every
  surface.
- **Notes mid-job.** The owner can send a running job a note through the conversation; it is taken into account from
  that point, within the plan already approved.
- **RESUME files.** Every job brief has a resume file and a registry line, so work cut off by a usage limit or a
  restart resumes exactly where it stopped. Limit-paused jobs are resumed automatically.
- **Approval follow-ons.** A job that needs a privileged step submits it last with a follow-on brief and finishes;
  the follow-on job fires when the owner approves.

## More than one model provider

- **Codex lanes** (opt-in): read-only research and chore helpers can run in parallel on a second provider's plan,
  each with its own brief and label; the parent merges and cross-checks their answers. Never for security work or
  anything secret, and they never write.
- **Batch lanes**: public read-and-report jobs are queued for a scheduled cloud Claude routine, reached through an MCP
  task bridge with its own refusal gate, ledger and per-window usage. The phone and CLI show the batch queue.

### The compute pool (built, off by default)

OSWIN's own router can treat every configured provider as one pool: Claude, ChatGPT, any OpenAI-compatible service, or a
model on the home server. The owner sets a weight per provider; the router also counts how much of each plan is left,
and falls back when one fails.

- **Hard rules come before weights.** Security work, secrets, health data and anything that writes are filtered first, so
  no weight can send them to the wrong place.
- **A direct request wins**, inside those same rules. A running job never changes provider midway.
- **With it off, nothing changes**, and a test holds that. Providers beyond Claude and ChatGPT are read-only and stay
  off until configured.

## Identity and traceability

Pushes, pull requests and merges are made by a dedicated GitHub App identity, not a personal login, and test results
are posted on each pull request as a check run by the same identity (see [Rigor](rigor.md)). Every job's steps, tool
uses, files changed and cost land in a live ledger that the cockpit and the usage reports read.

![The CLI cockpit with a busy job tree](../../media/neutral/cli-split.png)

## On film

[![A lead job starts two helpers mid-job; they appear under it on desk, phone and watch](../../media/reels/posters/f-agents.jpg)](../../media/reels/conversation-b-captions.mp4)

- [conversation reel](../../media/reels/conversation-b-captions.mp4) ([stand-in voice cut](../../media/reels/conversation-a-voice.mp4)) at 1:00: the lead starts two helpers that were not in the plan, and they fold back into it before one report.
- [dense cut](../../media/reels/ecosystem-dense.mp4), chapter 7 at 5:03: a read-only desk look by an Analyst, research batches and the weekly audit's research pass.
- [dense cut](../../media/reels/ecosystem-dense.mp4), chapter 1 at 0:08: one job and its helper on every board.

All reels and their chapters: [Reels](../reels.md).
