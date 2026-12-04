# Offline access and updates

Copyright © 2026 Christopher Snow.

This course reuses the verified release and two-phase restart protocol described in [CUDA C++ Lab](https://github.com/snowch/cuda-cpp-lab/blob/main/docs/offline-update-design.md). Its numerical experiments use ordinary JavaScript workers, so there is no Python or WASM installation to manage.

## Learner experience

App status is available in every page header. Small version checks happen automatically; they do not download the whole course. Normal online visits request current HTML, whose dependencies are pinned to one immutable release. An open lesson is never replaced automatically.

Choose **Save offline copy** before disconnecting. The saved copy includes all 23 lessons, worked examples, reference pages, diagrams, the local font, numerical models and experiment workers. CSV, notes and report downloads are generated locally and work offline. External reference websites and other labs require a connection.

**Up to date online** describes online freshness. Only a complete byte-count and SHA-256 verification permits **Downloaded and ready to use offline** and its tick. **Update offline copy** stages the next complete release and then offers **Restart to update**. It needs no second download. Cancellation keeps verified files for resumption; interrupted transfers resume when the connection returns. A failed update leaves the previously verified copy usable. **Repair offline copy** recovers missing or damaged files while online.

Removing the offline copy requires confirmation. It removes only this course's downloaded files, not notes, report drafts, recorded capstone runs, preferences or other labs. Browsers can still evict storage; readiness is verified rather than inferred from a completion flag.

## Saved work and restart

The service worker asks every open course window to prepare before switching the selected release. Active experiments, CSV generation, text composition or unavailable storage veto the restart. Each window saves and reads back an IndexedDB snapshot and stores its own snapshot token in session storage. Editing and navigation are briefly locked while preparing. Abort unlocks every window; commit reloads each window only after all acknowledge.

Snapshots preserve form values, predictions, explanations, report and investigation notes, knowledge-check feedback, disclosures and reading position. Generated experiments preserve their six actual run records and next run number; restoration rebuilds tables and canvas plots from those records. Legacy experiments preserve their genuine rendered output and internal comparison maps, so the next run still compares against the previous run. Restoration does not execute an experiment or invent a replacement result. Existing localStorage keys remain intact.

A missing worker is an infrastructure failure. Keep earlier output and show a persistent native recovery dialog with a dimmed backdrop, Reload lesson and Stay on lesson. Reload saves the same verified snapshot first; failed storage blocks it. Ordinary experiment validation remains inline.

## Build and publication

The build clears only its owned output directory; custom output directories must be empty. It fingerprints the output and worker contract, copies assets to `releases/<id>/`, pins HTML assets, and emits exact bytes and SHA-256 for every required file. Font and worker imports resolve relative to their pinned modules/stylesheets. Service-worker installation does not silently download the course.

Before publication, discover legacy dependency aliases from published HTML, JavaScript imports, versioned workers, stylesheets and the prior runtime manifest, then preserve them along with the two prior immutable releases. Newly fingerprinted assets must not erase an old worker that an open lesson has yet to load. Requests retry transient transport failures up to three times; bad hashes and missing declared dependencies still stop publication. Verify fetched bytes; abort publication if preservation fails. The publish job consumes the already-tested build artifact, so a publication-only retry does not repeat numerical and browser checks. Tests import the actual retention helpers and exercise the publication entry point, guarding against incorrect adapter import paths.

## Functional verification

`npm test` checks the existing numerical examples, deterministic complete builds, every manifest byte and hash, pinned lesson assets and exact-byte retention including rejection of corruption.

`npm run test:browser` saves the complete course before running anything, closes the browser, stops the HTTP server, reopens offline and runs all 23 genuine experiments. It checks original and edited runs, restored generated and legacy comparisons, unvisited lessons, CSV/report exports, safe removal, four widths in both themes, keyboard focus and modal cancellation. A separate small two-release fixture checks cancellation/resumption, failed-update recovery, two-window busy/storage veto and atomic restart with independent saved work. Fixture records are protocol evidence, not numerical experiment output.

Functional tests and author review do not establish learning effectiveness or physical Android performance.

## Publication artifact closure

Verify the artifact downloaded by the publish job, not only the build directory in the check job. Actions uploads must include hidden files. The publish gate reads both manifests and verifies the presence, length and SHA-256 of every required immutable file before retaining older releases or deploying. Tests deliberately remove and corrupt a required hidden file; both failures must block publication.

`.nojekyll` is a deployment marker, not course content. Keep it outside the offline manifest. The first Python deployment listed the empty marker while Actions omitted hidden files, which prevented completion of a public offline save despite local tests passing. A narrow migration removes only that exact empty marker from retained manifests; every actual lesson/runtime byte still requires its original hash. Public verification must audit the deployed files and perform a fresh-browser save and cold offline run.

Pages artifact listings can lag a successful upload. Use an attempt-specific artifact name and wait for two consistent API listings before asking Pages to deploy. A bounded timeout fails publication without changing the live site. For publication-only recovery, `publish-verified.yml` accepts a completed main-branch course run only when its `check` job passed. It downloads that run’s verified artifact, checks its source commit and every promised file, preserves older assets and deploys without rebuilding or rerunning lessons. Both publication paths share a concurrency group.

## Permanent compact header indicator

The existing **Offline** action remains a single-line label and a 24px
icon, with at least a 48px target. Match the Pico reference: a lower-right
15px circular badge, 2px surface border, 11px glyph, offset −5px/−3px.
Use a green tick (#176b5b) only for a verified saved offline copy (current or earlier version) or a verified consented update ready after restart;
blue activity (#175cd3) for real preparation, verification or transfer;
grey dash (#52616b) for a copy not yet saved; red exclamation (#b42318)
for unavailable offline access, terminal download failure or a copy needing
repair; amber pause (#946200) for a genuinely interrupted, resumable transfer only when no verified offline copy remains.
An explicitly cancelled first download is not a runtime failure. The separate
existing upper-right update dot reports update availability without
overwriting the current-copy status. An online freshness-check failure,
ordinary program error, successful run or execution stop does not change
offline readiness. Actual program state and recovery stay in the experiment.
Keep the same button action and accessible name, with a polite status
announcement and the detailed native dialog. Shapes supplement colour;
activity stays static under reduced motion. Do not introduce a header
runner where no runner control exists. Verify real save, interruption,
failure, recovery, keyboard and narrow-theme layouts in browser tests.

A verified earlier copy is still ready while a different online release is
open, including when the new transfer is paused or fails verification. The
green badge and accessible announcement identify that earlier copy; the
existing dialog retains the error and recovery details. A prepared, verified
update with offline consent is ready after restart and labelled accordingly.
Blue still represents active transfer/verification; a paused update with a
verified copy keeps green and announces the pause separately.
