English | [简体中文](CHANGELOG.zh.md)

# Changelog

## 0.4.3 — 2026-12-22

- Verified against DSH 0.3.0-rc.4: the Host events, live agent/job/session services, authenticated web route, and client slot surfaces still match. Declared `engines.dsh: ^0.3.0-rc.1`.
- Turning the feature on while sessions or background jobs are already running inside the active window now adopts that work: when it finishes, the idle wait and countdown run normally. Enabling outside the window, a window boundary, and DSH startup still do not adopt pre-existing runs.

## 0.4.2 — 2026-12-13

- Removed the chevron from the action field so its label is centred without an asymmetric left/right offset.

## 0.4.1 — 2026-12-13

- The idle unit is now `分` (English `min`). The numeric input width follows its digits, so the number and unit stay centred together in both fields.

## 0.4.0 — 2026-12-13

- DSH 0.3.0-rc.1 compatibility: the Host route now registers with `auth: 'required'` and uses the authenticated owner Peer DSH passes in, instead of re-running the plugin's old local trust fence behind the web server. Remote (non-owner) peers are refused; older DSH builds fall back to the previous check.

## 0.3.18 — 2026-11-24

- The enable confirmation shows the plan on two lines: action plus active window, then idle/countdown timing.

## 0.3.17 — 2026-11-24

- Removed the disabled-state explanation line and compacted the running summary to non-zero counts only, e.g. `运行中：1 会话 · 2 任务`.
- Shortened the enable confirmation to a short title plus the plan line; the safety note stays in the footer.

## 0.3.16 — 2026-11-24

- Shortened the outside-window detail to `{window} 内检测。` / `Only inside {window}.` so it stays on one line.

## 0.3.15 — 2026-11-24

- Reserved the dash column in the field grid so the action, idle, and countdown fields are exactly as wide as the end-time field and share its left edge.
- The time picker now names the field it is editing (start/end) and highlights that field with the brand border.

## 0.3.14 — 2026-11-24

- Unified the time picker with the action menu: same menu surface, border, radius, shadow, hover and selected tokens; removed the inset column background and selected outline, and added a divider above the footer.

## 0.3.13 — 2026-11-24

- Compressed the time picker from 200px to 150px (matching the field column): shorter rows, smaller labels and footer buttons, anchored to the whole time row.

## 0.3.12 — 2026-11-24

- The panel now measures the sidebar footer action row and matches its width and left edge, including when the sidebar is resized. Internal fields and labels were tightened to fit.

## 0.3.11 — 2026-11-24

- Shortened the outside-window status line to `仅在 HH:MM–HH:MM 内检测。` / `Only detected inside HH:MM–HH:MM.`

## 0.3.10 — 2026-11-24

- Compressed the panel from 280px to 260px: tighter body padding, a 156px field column, and slightly smaller row labels. Alignment, centred content, equal-width buttons, and the field-width action menu are preserved.

## 0.3.9 — 2026-11-24

- Shortened the footer tips to two short lines: one for the shutdown/hibernate warning and one for cancellation. The DSH-only scope and quit behaviour remain documented in the README.

## 0.3.8 — 2026-11-24

- Panel width is now 280px, matching the default DSH left sidebar width. The field column is 165px; alignment, centred content, equal-width buttons, and the field-width action menu are preserved.

## 0.3.7 — 2026-11-24

- Removed the active-window hint line from the panel; the README keeps the rule.
- Narrowed the panel from 340px to 300px and the field column from 200px to 170px. Alignment, centred content, and the equal-width action buttons are unchanged; the action menu still matches its field.

## 0.3.6 — 2026-11-24

- Narrowed the sidebar panel from 400px to 340px. Field and button dimensions, alignment, centred content, and the action-menu width are unchanged.

## 0.3.5 — 2026-11-24

- The action menu now uses exactly the field's width and aligns with its left and right edges.

## 0.3.4 — 2026-11-24

- Centred the content of the aligned fields: the action label, and the number plus its unit, sit in the middle of their box like the time fields. The action chevron stays at the right edge.

## 0.3.3 — 2026-11-24

- Replaced the native action `<select>` with a theme-matched dropdown: the menu surface, rounded corners, hover and selected states now follow DSH tokens, and the native blue highlight is gone.
- The menu opens aligned to its field, focuses the current option, and closes on outside click, Escape, or selection.
- Renamed the no-op action to "No action" (仅提示) so it fits the aligned field label.

## 0.3.2 — 2026-11-24

- The action menu, idle field, and countdown field now use the same width as the end-time field and align vertically with it. The time row keeps its two equal fields.

## 0.3.1 — 2026-11-24

- All form controls share one right-aligned column: the action menu, number fields with inline units, time fields, and the background-jobs switch line up with the same height and width.
- Action buttons (save, dry run, cancel, reload) render at equal widths and heights, and no longer shift when status text appears.
- Removed the redundant "Trigger" section heading; a divider now separates the status area from the settings rows.

## 0.3.0 — 2026-11-24

- The active window now gates the whole feature: outside it nothing is detected, timed, armed, or executed.
- Only a run observed starting inside the window arms the scheduler. A project already running when the window begins no longer counts, even if it ends inside the window.
- An armed plan or running countdown is cancelled when the window ends.
- The sidebar panel is more compact: per-field hint paragraphs are gone, leaving one short window hint, one safety line, and one footer line.

## 0.2.0 — 2026-11-19

- Moved the entry point into the left sidebar footer (`sidebar.footer.action`); the separate Settings page is gone.
- Added an anchored settings panel with status, plan summary, confirmation before enabling a destructive action, and inline errors.
- Countdown now appears in the sidebar row and the panel, with a bottom-right fallback pill when the sidebar is a rail or hidden.
- Replaced native time inputs with a non-looping hour/minute picker; clicking a field no longer selects digits.
- Numeric fields are digit-only, reject negatives, strip leading zeros, and clamp to their documented ranges.
- The action is captured when a countdown starts; changing the action cancels that countdown. A dry run is refused while a real countdown runs.
- Clearer idle-wait status copy and better placement in narrow/drawer layouts.

## 0.1.0 — 2026-11-15

- Initial release: host watcher for sessions and background jobs, idle wait, configurable countdown, shutdown / hibernate / lock / notify-only actions, active window, local trust-fenced API, settings file under `$DSH_HOME`.
