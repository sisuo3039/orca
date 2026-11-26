## ELI5

Open Commander Center to see which projects need attention and talk to the agent coordinating them. Save the goal, progress, and next step in Memory. From a second computer signed into the same account and organization, find the handoff and open an editable draft for the next agent. A paired phone can reach these records through a desktop where sharing is enabled.

## What Changed

- Commander Center brings project status, decisions, handoffs, and Memory together. **Talk to Commander** opens the coordinating agent’s chat on the selected host.
- Memory stores human-readable Markdown with author and revision history. People can set project guidelines, delegate scoped access, and control recurring answers. Worker dispatch can use an applicable routing guideline to choose a model and reasoning effort.
- Search handoff goals, progress, and next steps across projects or within one project. Results are recent first and paged. Preparing a worker draft checks the saved revision and includes applicable human-edited guidelines. The user can review the draft before sending it.

## Why

Finding a blocked agent across several hundred sessions used to mean checking each project. A project-level summary now shows which projects need a decision and lets the user open the affected agents. A local chat transcript only follows its host, so the account service stores an explicit handoff that another host or paired phone can retrieve. Paging keeps the initial transfer small as the library grows.

## Linked Issue

Fixes #49984

Related discussions include #20772 and #22963.

## Visual Proof

The desktop pair shows the same 1340 × 860 fixture. The earlier Commander build lists handoffs. The updated view adds a project selector, text search and save times. Select either image for the full-size capture.

| Before handoff search | After handoff search |
| --- | --- |
| [![Handoff list before project filtering and search](https://raw.githubusercontent.com/sisuo3039/orca/8bfcbb9064d4933a026649fd77b012917bbd3770/01-desktop-before.png)](https://raw.githubusercontent.com/sisuo3039/orca/8bfcbb9064d4933a026649fd77b012917bbd3770/01-desktop-before.png) | [![Searchable handoff list with project selector and save times](https://raw.githubusercontent.com/sisuo3039/orca/8bfcbb9064d4933a026649fd77b012917bbd3770/02-desktop-after.png)](https://raw.githubusercontent.com/sisuo3039/orca/8bfcbb9064d4933a026649fd77b012917bbd3770/02-desktop-after.png) |

The desktop overview shows 300 agents across 12 projects and highlights projects with blocked work (1280 × 860).

[![Commander overview showing fleet totals and blocked projects](https://raw.githubusercontent.com/sisuo3039/orca/8bfcbb9064d4933a026649fd77b012917bbd3770/04-fleet-after-upstream-sync.png)](https://raw.githubusercontent.com/sisuo3039/orca/8bfcbb9064d4933a026649fd77b012917bbd3770/04-fleet-after-upstream-sync.png)

The paired phone shows a saved goal, progress, next step and **Resume in Commander**. Captured in touch-enabled Chromium at 390 × 844.

<a href="https://raw.githubusercontent.com/sisuo3039/orca/8bfcbb9064d4933a026649fd77b012917bbd3770/03-paired-phone.png"><img src="https://raw.githubusercontent.com/sisuo3039/orca/8bfcbb9064d4933a026649fd77b012917bbd3770/03-paired-phone.png" width="260" alt="Saved phone handoff with the Resume in Commander action"></a>

## Testing

- [ ] I manually tested these changes locally
- [x] Automated tests added or updated
- [ ] Every added test has been individually verified to fail when its change is reverted

Commit `453fcbdc9` passed all 53 checks selected by `pnpm check:changed --base=046268f9 --maxWorkers=2` on Linux. All 35 tests in `pnpm test:commander` passed on the follow-up implementation, including persistence, scoped and legacy grant renewal, cross-checkout Git handoff, and tenant isolation. The slow-refresh regression passed on `453fcbdc9`. The previous review revision, `69034c8f9`, passed all 53 checks selected by the Linux repository gate and both GitHub checks, `clean` and CodeRabbit. The preceding upstream sync also passed 56 focused desktop and CLI tests and 12 focused mobile tests. Headless Chromium exercised a 300-agent fleet, search, and drill-down to four blocked agents. A paired phone exercised saved-handoff lookup and resume across two isolated desktops, idempotent retries, and access revocation. Compact, keyboard-height and landscape layouts and Back navigation during loading were exercised.

To reproduce, sign into the same test account and organization on two isolated desktop profiles using the same Commander Memory service. Save a handoff with a distinctive next step on the first host, then search for that phrase on the second and prepare a new worker draft. Check that it includes the selected revision and the project’s guidelines. Enable phone sharing on the first host and repeat the search from a paired phone. Physical-device, macOS, Windows, real SSH-host and live staging checks are still open.

## Performance

- **Desktop and phone reads.** While the desktop Memory index is open, the renderer requests its current results through IPC every 30 seconds in a focused window, about every two minutes when visible but unfocused, and pauses this timer when hidden. Typing in search waits 200 ms before changing the query. On a foreground paired phone, the open Memory view checks access immediately and every 15 seconds, with at most one status request in flight.
- **Account history.** In an earlier Linux acceptance run with 301 handoffs, loading the whole library transferred 324,950 bytes. The largest page of 50 summaries transferred 17,389 bytes, about 95% fewer. Fetching guidance for the selected draft transferred 192 bytes. Older Memory services use a full-list fallback. A successful edit appends a SQLite revision and updates the current-page index in the same transaction, so retained history grows with edits.
- **Optional recording.** A change to the fleet schedules project checkpoint work. An active recorder batches changes with a 30-second gap between successful passes. A changed batch reads the current pages once and sends a checkpoint write only when the stored project content differs. Separately, automatic session recovery stages changed local Codex or Claude turns on disk and can run a background Git status with a five-second timeout. Pending entries survive a restart and are removed after delivery.
- **MCP and mobile.** A subscribed MCP briefing refreshes 30 seconds after the previous read finishes. Each collection lists projects and pages of runs per host, then requests task counts and pending decisions per non-legacy run. Cost scales with hosts and goals. In the review revision the hosted phone bundle reproduced across builds at 11,532,812 eager bytes against an 11,550,720-byte limit. Project agents can now page handoff summaries. In a synthetic SQLite fixture of 300 pages, including 20 valid handoffs, requesting one handoff transferred 149 bytes and returned the matching count. Reading the same project’s wiki in full transferred 985,585 bytes. Computing the count still validates matching handoff bodies on the server.

## Risk

**High risk.** An account switch, revoked phone share, or concurrent edit could expose the wrong record or start a worker with stale guidance. Scoped identity checks and pinned revisions cover those boundaries. Both desktops need the same deployed Memory service for cross-device recovery. Reverting the desktop integration removes the new entry points. Paired phones lose Commander Memory access through a reverted host. Markdown pages and revisions already written persist in the service database.

## AI Disclosure

OpenAI Codex assisted with implementation, independent code and UI review, and testing.

## Review

The review pass added regression coverage for account changes during a write, a discarded phone account’s pending callbacks, project-grant replacement, backup-index recovery, and missing worktrees. The recovery publisher already keeps the saved goal after successful delivery. An ambiguous first settled turn with no distinguishable prompt is skipped to protect inherited work. In phone-sized Chromium, two isolated desktops exercised a shared handoff and revoked access. A separate run covered account switching, reviewing conflicting recurring answers, retrying with the latest revision, and canceling resume.

Git patch creation now sets its own context length. Applying a patch verifies its saved base while holding the branch and staging-area locks. On Linux, the CLI suite passed with Git 2.25.5 and with the reftable backend in Git 2.56.1. A competing checkout left the original index and working tree intact. Saving tracked edits now preserves staged and unstaged changes to different paths. A path containing two different staged and unstaged versions is reported before publishing the handoff. The code graph resolves tracked package entry points and distinguishes CommonJS imports from unrelated methods called `require`. On Linux it reads current files when it can verify their opened paths. Other hosts read indexed blobs, so stage an edit to include it in the graph. The graph reports its source mode.

Follow-up fixes bind renewed grants to the issuing account and organization, keep slow or superseded phone and desktop reads scoped to the correct view, and preserve literal question marks in search. New and legacy grants were tested against two tenants. Phone search was changed while an earlier request was still pending, exercising successful, failed, and manually retried reads.

The upstream sync preserved per-session MCP credentials, private Commander identity and current host provider selection. Remote agents with matching pane keys retain their distinct execution hosts. Tests exercised project-scoped worker placement and the separation between phone, desktop and worker permissions.

## Agent skill upstream boundary

- [x] Not applicable, or this change copies or mechanically translates no upstream skill-installer source, tests, fixtures, registry entries, path tables, comments, or documentation.

## Notes

Expo produced optimized Hermes bundles from the phone code in `453fcbdc9` for both iOS (33,325,061 bytes, 108 assets) and Android (33,277,600 bytes, 111 assets). The bytecode headers and manifest assets were verified. Phone interactions were exercised in touch-enabled Chromium. Signed native installation, physical-device runtime, and store distribution remain unverified. Commander chat stays on its selected execution host. Memory and explicitly saved handoffs are shared across authorized hosts. Transferring tracked, uncommitted code uses a separate opt-in Git handoff.

## Checklist

- [ ] This PR is small and focused
- [x] I explained what changed and why (ELI5, the user-facing before/after, the mechanism, and why over the alternatives)
- [x] I described the risks, affected users and rollback steps
- [x] Before/after screenshots included for UI changes
- [x] Self-reviewed for correctness, security, and performance
- [x] Cross-platform, SSH/remote, and path/shortcut impact considered (or N/A)
- [ ] `pnpm lint`, `pnpm typecheck`, `pnpm test`, and `pnpm build` pass (or CI will cover; local preferred)
