# Offline interaction review

Copyright © 2026 Christopher Snow.

The UX skill from the author's Causal Inference Lab was applied before implementation and after browser checks. The learner's next action is Save offline copy in App status; online freshness and a verified downloaded copy are distinct states. The one-time save is explicit. Details are optional, while readiness, progress, cancellation, update and restart remain visible. The dialog has a dimmed backdrop, keyboard focus handling and a persistent error message.

No lesson prerequisites or numerical models changed. The journey diagram now labels 18 minutes as an illustrative single trip and states that its five values were not sampled or measured, are assumed equally likely and average 22 minutes. Its 20% late-arrival calculation still uses the visible 25-minute limit, counting a trip exactly at the limit as on time.

Saved learner work retains its original keys. A restart restores recorded evidence without rerunning it. Generated experiments restore actual run records and plots; legacy comparisons restore their underlying maps as well as visible output. External reference links are identified as needing internet access.

Verification commands and failure cases are described in offline-update-design.md. Browser journeys cover four widths, both themes, visible instructions, native modal cancellation, genuine offline experiments and interruption/restart paths. Test-harness failures are retained in the execution logs and are not presented as product failures or passing checks. Functional verification is separate from evidence of learning effectiveness.

Publication review: a real public asset audit identified a required empty `.nojekyll` marker omitted by Actions. The fix excludes that deployment-only marker, preserves hidden upload files and verifies the downloaded publication artifact. Regression tests cover a missing or corrupted hidden dependency and retention of the earlier marker-affected release. This addresses the build-to-deployment gap; it does not change lesson models or prerequisites.

## Shared header icon controls

UX and learning-design review: compact Material 3 theme/offline actions replace header text controls; 48px targets, action labels, tooltips and focus outlines preserve discoverability and keyboard access. Existing native theme handlers, offline verification, saved work, runner controls and subject-specific links remain authoritative. The saved badge requires a verified current offline copy; an update dot identifies an offered update. Go keeps a status icon because it offers no complete offline copy. No lesson sequence, teaching claims or prerequisites change. Review phone/tablet/desktop, both themes, keyboard, storage denial and the real save/update state transitions. Functional evidence is recorded with the change; it does not establish learning effectiveness.


## Visible header labels (2026-11-26)

UX and learning-design review: retain the Material symbols and add visible
**Offline** and **Theme** labels so touch users can identify the actions without
a tooltip. The Code runner name and state, subject-specific tools, native theme
preferences and verified offline/update badges remain. Controls fit their text,
use at least 48px touch targets, and wrap on narrow screens rather than hiding
labels. No execution, lesson instructions, progress or saved-work contract changes.
The shared [course design guide](https://github.com/snowch/cuda-python-lab/blob/main/docs/course-design-guide.md#theme-and-offline-icons)
records this rule. Validation covers the built header at 320, 390, 820 and 1440px
in both themes, keyboard focus, modal opening/Escape, persistence and project-local
asset requests. Functional checks do not establish learning effectiveness.

## Compact offline status indicator

Applied repository offline and UX guidance. The next action remains the
existing Offline dialog; its real worker verification and transfer state
drive the badge. Existing reading, runnable examples, local results and
recovery are unchanged. The badge and status announcement do not add an
action, a visible text row, or a keyboard stop. Online release notices
remain distinct from verified current-copy readiness. Automated browser
regression covers cancellation, real worker registration failure and first-save hash mismatch, retry, paused
update, ready status, geometry at 320/360/390/820/1440px in both themes,
reduced motion and keyboard operation. See offline-update-design.md for the
permanent guideline. These functional checks do not establish learning
effectiveness.

### Prior-version readiness correction

Real two-release verification keeps the earlier offline copy ready while the
new online version fails byte verification or its update transfer pauses.
The accessible status identifies which version remains usable. A fresh
first-save interruption shows amber; terminal hash mismatch without a
verified copy shows red; a genuine retry returns green. Existing execution
and saved-work controls remain unchanged.
