# Handoff State Design

## Goal

Add an optional `agent.handoff_state` workflow setting so Symphony can move an issue out of active pickup states after a successful Codex turn.

## Design

When `agent.handoff_state` is unset, Symphony preserves the current behavior: after a normal Codex turn, it refreshes the issue state and continues while the issue remains active.

When `agent.handoff_state` is set and a Codex turn completes normally, Symphony refreshes the issue. If the refreshed issue is still in one of `tracker.active_states`, Symphony calls `Tracker.update_issue_state/2` with the configured handoff state. After a successful handoff, the runner stops instead of launching another turn.

If the state update fails, Symphony returns an error for the run. This makes the handoff failure visible instead of silently re-running the issue and spending more Codex tokens.

## Implementation Plan

- Extend `Config.Schema.Agent` with optional `handoff_state`.
- Add test helper support for rendering `agent.handoff_state`.
- Update `AgentRunner` to call the tracker state updater after a successful turn when the issue is still active.
- Keep the issue-state fetcher injectable and add an issue-state updater injection for focused tests.
- Document `agent.handoff_state` in `README.md` and the sample `WORKFLOW.md` contract.
