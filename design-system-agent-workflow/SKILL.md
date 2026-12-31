---
name: design-system-agent-workflow
description: How to build and evolve a custom shadcn/ui design system live with AI coding agents (Claude Code, Codex), defining rules in real time without losing track of them.
---

# Design system agent workflow

A working guide for building a custom design system on top of [shadcn/ui](https://ui.shadcn.com) while coding live with AI agents, one after the other (for example Claude Code, then Codex), and defining the rules as you go.

Adapted from the ideas in [Harness, Memory, Loops & Graphs: The Architecture of Reliable AI Agents](https://x.com/bubbubbdex/status/2129596721445454323), narrowed to design-system work.

## The core problem

When rules are invented live, three things go wrong:

1. **Rules drift.** A decision made in one session gets forgotten or contradicted in the next.
2. **Experiments become law.** A spacing value you were "just trying" gets copied into every component.
3. **Reviews are vague.** "Review this" produces opinions; it doesn't check the work against your rules.

Everything below exists to prevent one of those.

## 1. One rules file, read by every agent

Keep a single source of truth in the repo that both agents load, such as `AGENTS.md` (and point `CLAUDE.md` at it).

Write every rule with a one-line reason:

```md
- Use `--radius-md` (8px) for all interactive controls.
  Why: buttons, inputs, and selects should read as one family.
- Never use raw hex values in components; use tokens from `tokens.css`.
  Why: themes and dark mode only work through tokens.
```

The reason matters. When a later rule conflicts, you (and the agent) can tell which one wins and whether the old one still earns its place.

## 2. Separate "decided" from "trying out"

Split the rules file into sections:

```md
## Decided
Rules every component must follow.

## Trying out
Experiments in progress. Do not apply outside the components listed.
- Spacing scale based on 4px steps. Applied to: Button, Input.

## Rejected
Ideas we tried and dropped, with why.
- 6px radius on cards. Felt too tight next to 8px controls.
```

- **Decided** is the contract. Agents enforce it everywhere.
- **Trying out** is a hypothesis. Agents apply it only where listed.
- **Rejected** stops a fresh session (or the other agent) from re-suggesting the same idea.

Promote a rule from "Trying out" to "Decided" explicitly, never silently.

## 3. Start each task with a small contract

Before asking an agent to build or change a component, state:

```yaml
component: Select
objective: Match the Input's height, radius, and focus ring.
must_not_change:
  - The public props API
  - Keyboard behavior from Radix
done_when:
  - Uses only tokens from tokens.css
  - Matches Input in light and dark themes
  - Passes lint and type checks
```

This is enough structure to guide the work without dictating every edit.

## 4. Turn important rules into checks

Text rules get ignored; checks don't. Where you can, back a "Decided" rule with something that fails loudly:

- A lint rule that bans raw hex, `rgb()`, or arbitrary Tailwind values (like `p-[13px]`) in `components/`.
- A lint rule or test that only allows spacing and radius from your token scale.
- Type checks on variant props so off-system variants can't be passed.
- Storybook (or a simple gallery page) with every component in light and dark, so visual drift is easy to spot.

A check also lets one agent verify the other's work instead of guessing.

## 5. Review against the rules, not "quality"

When Codex reviews Claude's work (or the reverse), ask a specific question:

> For each rule in `AGENTS.md` under "Decided", does this diff follow it? List any violations with the file and line, and anything you couldn't verify.

Not:

> Review this.

And keep the reviewer from editing the rules or checks that judge the work. If a rule needs to change, that's your call, made in the rules file.

## 6. Send back only what broke

If one component breaks a rule, return just that component with the rule it broke:

```yaml
component: Card
verdict: rejected
reason: Uses shadow-lg; Decided rules allow only shadow-sm and shadow-md.
scope: Fix Card only. Leave Button, Input, and Select as they are.
```

A broad "clean everything up" request risks changing parts that were already right.

## 7. Make "not done" visible

Ask agents to report one of these, never just "finished":

- **Done**: meets every item in `done_when`.
- **Blocked**: couldn't proceed (for example, a missing token or a failing build unrelated to the change), with why.
- **Partial**: what's done, what's left, and what wasn't verified.

A broken dev server is not the same as a failed component.

## 8. Keep a short session log

At the end of a live session, have the agent append to `DECISIONS.md`:

```md
## 2026-12-31
- Decided: 8px radius for controls (was trying out).
- Rejected: 6px card radius.
- Next: align Popover and Dropdown with the new focus ring.
- Unverified: high-contrast mode.
```

The next session, or the other agent, picks up from here instead of from the whole chat history.

## 9. Don't turn every fix into a rule

When something goes wrong once, fix it locally. Only promote it to a rule if it keeps happening. Each rule has a cost: more for the agent to read, more chances to conflict. Every so often, prune rules that no longer earn their place.

## Quick checklist

- [ ] `AGENTS.md` has Decided, Trying out, and Rejected sections, each rule with a reason.
- [ ] Each task starts with objective, must-not-change, and done-when.
- [ ] Key rules are backed by lint, types, or a visual gallery.
- [ ] Reviews check each Decided rule, not general quality.
- [ ] Failures go back scoped to the one component.
- [ ] Agents report done, blocked, or partial.
- [ ] Each session ends with a `DECISIONS.md` entry.
