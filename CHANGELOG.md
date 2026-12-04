# Changelog

## 0.3.1 (2026-12-04)

- Tooltips use the strip's colours: the percentage and turns left in the warn or alert colour, growth in its blue, and the secondary words dimmed.

## 0.3.0 (2026-12-04)

- Warn and Alert also follow turns left: the band turns amber at 20 turns left or fewer and red at 5 or fewer, whichever comes first with the fill thresholds. Both are new Settings rows; 0 turns one off.
- The turns text is no longer dimmed while calm.
- Fixed: in a narrow split view the band's figures ran into each other and "Compact after this turn" broke onto two lines. Now only the turns text shortens, ending in "…".
- Each figure in the strip shows a tooltip on hover with its full wording, and now highlights where you point instead of only at its edge.

## 0.2.2 (2026-10-21)

- Clears the plugin directory's blocking check on the band's click area, which 0.2.1 did not: the mod no longer declares anything named `Client`. No change to the mod's behaviour.

## 0.2.1 (2026-10-21)

- Clears the plugin directory's blocking check on how the band's click area is drawn. No change to the mod's behaviour.
- README: says that **Compact** runs `/compact <focus>` as if typed, and that the mod runs no other command.

## 0.2.0 (2026-10-21)

- The band appears as soon as a session opens: it draws from Claude Code's free usage figures first and fetches the breakdown after.
- Before a session's first reply, the band shows the breakdown's own estimate, marked `~`, instead of "measuring".
- Last turn, Avg / turn and Auto-compact in survive a resume or an app restart: each session's context size per turn is kept in the mod's plugin storage (the 20 most recent sessions).
- A session with no history yet shows an estimated Avg / turn (marked `~`) from message tokens over prompts sent, so turns until auto-compact show at once.
- Strip: the percentage sits bold beside the bar; tokens, the last turn's growth (in its own colour) and "last turn" are spaced apart. The right side reads auto-compact, **Compact**, then a ↗ icon that opens the pane and a ▲/▼ arrow, replacing More / Less. Both name themselves on hover in a small dim line; a setting turns that off.
- Click anywhere on the band to open the breakdown, and anywhere on it to close it. It opens in four short stages from the strip and closes the same way.
- The open breakdown never scrolls: on a short band it gives up spacing, then its lowest legend rows ("+N more"). The legend takes three columns on a wide band.
- The pane opens with the keyboard focus, so its first click lands on Overview or Settings. In its Settings, number fields no longer repeat their label, and wrap in a narrow pane.
- On a narrow band the strip shortens ("~6 turns left", no "last turn", no "/ 1M"), then drops the growth and turns, so **Compact** and the arrow always fit.
- Fixed: **Compact** did nothing in the desktop app ("not available in a headless (-p / SDK) session"). It now runs `/compact <focus>` as if typed, so it works in every session; the snapshot and the compaction history are kept as before. The focus field has one Compact button instead of two.
- Opening and closing the breakdown no longer replays the bar's grow or the composition's fade; they animate only when the figures change.

## 0.1.3 (2026-10-15)

- Snapshots now always go to `.claude/context-snapshots/` in the session's working directory. The **Snapshot folder** setting is removed, so the plugin directory can read exactly which files the mod writes.
- README and privacy policy: an explicit list of the files the mod writes, what its compaction hook does, and what its one command does.

## 0.1.2 (2026-10-15)

- Fixed: the mod didn't load ("hooks module did not load"). Claude Code follows the mod's engine handle only into functions in the same file, so the snapshot writer's file access moved into the main module.
- Clears the plugin directory's blocking check on how the mod uses its engine handle.

## 0.1.1 (2026-10-15)

- Shown as **Context Control** in plugin listings, with a new description, a category and tags.
- Added an icon, a privacy policy, a changelog, and directory listing links (documentation, support, privacy).
- README: a text heading, a comparison with Claude Code's built-in context tools, an FAQ, and a full list of what the mod reads, sends and writes.
- No change to the mod's behaviour.

## 0.1.0 (2026-10-15)

First release.

- Band above the prompt: context fill, tokens / window, growth last turn, and turns until auto-compact. Expands to a breakdown of what fills the context.
- Compact with a focus: a field for what the summary must keep. Waits while Claude is working.
- Alerts: the band turns amber, then red, near auto-compact, and one toast fires at the alert level.
- Side pane (`/context-control`): a session chart with compaction markers, what fills the context, what is loaded on every turn, compaction history, and settings.
- Optional pre-compact snapshot: a Markdown handoff of recent prompts, files touched and open tasks, written before each compaction.
