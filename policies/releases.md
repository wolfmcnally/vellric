# Policy: Releases

This policy governs how a Vellric version is prepared, tagged and published on GitHub, and how the Windows bundle is built and handed out. It codifies what was done for 0.1.0, published on 2026-10-01, and for 0.2.0, tagged on 2026-10-10 but not yet published, whose Windows bundle has been used inside the owner's organisation. The commands live in [`project/docs/RELEASE-PREPARATION.md`](../project/docs/RELEASE-PREPARATION.md) and [`project/docs/INSTALLATION.md`](../project/docs/INSTALLATION.md#windows). This policy says which steps are required, in what order, and who takes them.

## Authority

- The owner must currently authorize the release and its scope. Within that scope the worker selects the SemVer bump from the actual changes since the previous release and records the version and rationale in the private release receipt. The owner need not supply the number. Honor any explicit version constraint and resolve any conflict with the owner before proceeding.
- Use a patch for compatible fixes, including test tooling corrections, a minor for compatible new functionality and a major for incompatible public changes. Choosing a version grants no authority to break compatibility, waive a gate, change the approved artifacts or add a distribution channel.
- The worker updates the version and guides, runs the gates, builds the artifacts locally and drafts the release notes. Tags belong to the owner (hard rule 1). A worker may create the selected version's tag only with the owner's explicit, current authorization to tag that release. Never move or delete a tag.
- The owner controls GitHub publication. A worker may create a draft, upload an asset or publish only with the owner's explicit, current instruction covering that action, release and artifact set. Any exception requires its own owner decision and applies only within the approved scope.
- No release goes to a package index. Windows binary distribution requires the current owner authorization and exact source/notice qualification below, retaining established distribution decisions for unchanged components.

## One-release ruling: v0.2.2 (2026-10-21)

The operator replied “Y” to this exact proposal:

> Before you sleep, one release decision is still pending: approve Vellric v0.2.2’s wheel/source archive for qualified Conric, native and OCR use, with cloud-vision acceptance explicitly left open? All other release checks, including the Windows CI fixes, would still be required.

As of 2026-10-21, the operator approved v0.2.2’s `vellric-0.2.2-py3-none-any.whl` and `vellric-0.2.2.tar.gz` for qualified Conric, native and OCR use, conditional on every other mandatory release gate passing. **Cloud-vision human acceptance remains OPEN and UNQUALIFIED.** This one-release exception does not close the real-provider tests, authorize provider calls or credentials, qualify cloud-vision output, or permit Windows binary distribution. The explicit instruction covers the qualified source push, lightweight `v0.2.2` tag and GitHub release with exactly those two assets. Qualification item 5 is excepted only for the still-pending cloud-vision human checks in `spotted-seagull`; all other qualification, review, CI, license, installation, reproducibility and publication checks remain mandatory. No later release inherits this exception. The retained `misty-hyena` action concerns acceptance of Windows support in 0.2.0 and external distribution of a Windows binary bundle. Neither is claimed or performed by this v0.2.2 project wheel/source release; the action stays pending, and the historical State entries below keep their original version scope. Automated Windows checks still must pass. The separately relayed current instruction explicitly says “Finish bounded repair, exact review/gates, source push/tag/GitHub release as explicitly approved”; this is the delivery scope, not a new inference from the one-word answer.

## One-release ruling: v0.2.3 (2026-10-21)

The operator replied “Y” to the exact question “approve the Vellric 0.2.3 release exception for only the unfinished cloud-vision human checks?” The proposal explicitly kept cloud vision unqualified and made actual publication conditional on resuming the paused delivery session. The session was explicitly resumed before this ruling was applied.

As of 2026-10-21, this current-release exception covers only qualification item 5's unfinished human cloud-vision checks in `spotted-seagull`, for `vellric-0.2.3-py3-none-any.whl` and `vellric-0.2.3.tar.gz`. The bounded native macOS watchdog correction and qualified Conric, native and OCR use remain the release scope. **Cloud-vision human acceptance remains OPEN and UNQUALIFIED.** The pending action stays pending; neither this ruling nor unchanged optional vision descriptions claim real-provider acceptance. No provider calls, credentials, Windows binary distribution or future inheritance are authorized. Every other mandatory review, local gate, exact-commit CI, installed-package, reproducibility, license, independent target qualification and publication verification remains required.

The existing release instruction, explicitly resumed for this version, covers the qualified source push, lightweight `v0.2.3` tag and GitHub publication with exactly those two frozen artifacts after the remaining mandatory gates pass. The temporary sanitized transport sidecar is preserved privately and removed from the draft before publication. The wheel and source archive remain unchanged by this policy-only ruling. No later release inherits this exception; the historical v0.2.2 ruling retains its original scope.


## Current Windows distribution ruling: v0.2.4 (2026-11-02)

The operator confirmed existing approval of the established unchanged bundle/runtime and directed completion of the standard Windows pipeline and current v0.2.4 ZIP without reopening a fresh entitlement investigation. The exact runtime hashes remain unchanged from the retained previously approved bundles; original notices, researched provenance and source material are preserved. The verbatim current ruling is retained in the private release receipt rather than publishing private conversation records.

For this scope, `qualified` records technical source/notice/artifact qualification and the established operator distribution disposition. It neither invents a Microsoft grant nor asserts newly acquired entitlement or license acceptance. The agent-added fresh-entitlement hold is superseded by this explicit current ruling. Actual assembly, reproducibility, fresh installed-ZIP offline Windows qualification and published-byte verification remain mandatory. No new licenses, contacts, credentials, grants, security changes, provider calls or modification of existing tags/assets are implied.

## Current release ruling: v0.2.5 (2026-11-04)

After a user inside an enclave without GitHub access could not install the 0.2.4 bundle with the resolving `--find-links` command from older bundle instructions, the operator directed: “do the 0.2.5 release that works standalone and clarified documentation.” This is the current authorization naming v0.2.5 for the standard pipeline: the project wheel, the source archive and the Windows ZIP, with the lightweight `v0.2.5` tag and GitHub release. The release corrects only the bundle's copy of the Vellric wheel, whose Conric requirement names the bundled version instead of the Git source, and clarifies the install and upgrade documentation. The runtime, dependency wheels, native binaries and notices are unchanged from the qualified v0.2.4 bundle, so the 2026-11-02 established-distribution disposition carries to this unchanged runtime. Every mandatory qualification, CI, installed-ZIP, reproducibility and publication check still applies. Cloud-vision human acceptance remains OPEN and UNQUALIFIED and outside the advertised scope; no earlier exception is inherited.

## Standard release contents (owner ruling, 2026-11-04)

The owner ratified these four rules as standing policy for every release from v0.2.5 on. They do not replace the release authorization, version selection, tagging and publication rules above or below.

1. **Three assets.** Every release publishes the project wheel, the source archive and the Windows ZIP `vellric-X.Y.Z-windows-x64-py313.zip`, built from the release tag. The ZIP needs no separate distribution ruling while the bundled dependency wheels, native runtime and notices are byte-identical to the last distributed bundle. A change to any of them needs fresh source/notice qualification and current owner authorization of that change.
2. **Offline install, proved offline.** The ZIP must install with no network access: no package index, no GitHub and no Git. The Windows workflow proves every install command any released bundle has documented, with pip's cache disabled and Git allowed no transport, until the release notes explicitly retire that command. At present these are the hash-checked `--no-deps -r requirements-wheels.txt` command and the resolving `--find-links wheels "vellric[ocr]==X.Y.Z"` command. A pass on a networked runner without those controls is not evidence of an offline install.
3. **Announced command changes.** When a bundle install or upgrade command changes, that release's notes and its `INSTALL.txt` say so and give the upgrade steps for an existing installation.
4. **Exact-version source.** The ZIP carries `sources/vellric-X.Y.Z.tar.gz`, byte-identical to the published source archive of the same version, which includes the bundle builder. `bin/windows-release assemble` refuses a closure without it.

## Version

- One version string, changed in one commit whose subject ends `; version X.Y.Z`. It appears in:
  - `project/pyproject.toml` and `project/vellric/__init__.py`;
  - the `vellric` entry of `project/uv.lock` (regenerate it with `uv lock`, never by hand);
  - the "current candidate" line of `README.md` and `project/README.md`;
  - `project/docs/INSTALLATION.md` (title and bundle name);
  - `project/docs/LICENSING.md` (first line);
  - `project/NOTICE`.
- Before tagging, search the tree for the previous version string and update every current-state mention. Dated historical records keep the version they describe.
- Tags are `vX.Y.Z`: lightweight, on `main`, at the exact commit that was qualified.
- A version names one commit (owner ruling, 2026-10-15). Once `vX.Y.Z` is tagged, the next change under `project/` bumps the version first, in that change or an earlier one.
- `project/packaging/release_version.py` enforces this in three places:
  - the pre-commit hook checks the staged tree, so the offending commit is never made;
  - `./bin/check all` and the Windows bundle builder check the working tree.

  Each refuses a version that is already tagged on different project content. Each also refuses when tags cannot be read: no Git checkout, a shallow clone, or a clone with no release tags. The CI checkouts that run the check fetch full history for this reason.
- A full-gate result saved before the owner tagged can still let a push through locally. CI re-runs the check on every push.

## Qualification before tagging

Everything below runs on the exact commit that will be tagged:

1. `./bin/check all` passes locally, with every warning explained.
2. Both GitHub workflows, Qualification and Windows, pass for that commit.
3. Wheel and source archive are built reproducibly with the fixed `SOURCE_DATE_EPOCH` and `project/build-constraints.txt`. Rebuilding from the source archive gives byte-identical files.
4. Fresh, isolated, locked installs of the built wheel complete native and OCR jobs on macOS and Linux, and `vellric doctor` reports the qualified engine identities.
5. Every file in `user-actions/` whose `blocks` names this release, or a capability it advertises, is closed.
6. Hashes, receipts and install results go into the local release evidence (`release-receipt.json` and its companion files). That evidence is never committed to the public tree, and the public history never carries private development records.

The [one clean checkout](human-in-the-loop.md#before-a-tag-or-publication-one-clean-checkout) rule already applies to every release; this section only places it in the release order. Run `./bin/check-release-worktrees` at the very start of release preparation, before item 1, and again immediately before each tag or publication action. That policy states the requirement and its remedy; nothing here adds to it or relaxes it.

## GitHub release

- Titled `Vellric X.Y.Z` and attached to tag `vX.Y.Z`, with the full commit ID as its target. It is not a prerelease.
- Created as a draft, checked, then published. (0.1.0 was created at 09:34 UTC and published at 10:04.)
- The project assets are `vellric-X.Y.Z-py3-none-any.whl` and `vellric-X.Y.Z.tar.gz`, byte-identical to the recorded hashes. The Windows asset is `vellric-X.Y.Z-windows-x64-py313.zip`, a standard release asset under the 2026-11-04 ruling above; it is attached only after the Windows binary closure and real installed-ZIP qualification below. Existing assets are never replaced or deleted.
- The notes follow 0.1.0's order:
  1. What the version provides.
  2. Licensing: AGPL-3.0-only with the retained MIT grants; dependencies install separately under their own licenses; the packages contain no dependency binaries, OCR programs or language data; read NOTICE before redistributing a bundled runtime.
  3. `Qualified source:` the full commit ID, then the gate, CI, install and reproducibility results actually observed.
  4. Known limits, such as the watchdog not being a sandbox.

  State only what was observed.
- After publishing, `gh release view vX.Y.Z` must show the expected tag, target and asset names. The downloaded assets must match the recorded hashes.
- A coordinated consumer release follows the publication order in `RELEASE-PREPARATION.md`. Live consumer changes need their own authorization.

## Windows bundle

- **Build.** Start from the tagged commit, in a full Git checkout with a clean tree. From `project/`, run `python packaging/windows_bundle.py --out dist`. The bundle targets Python 3.13 unless `--python` says otherwise, and the target goes into its name: `vellric-X.Y.Z-windows-x64-py313.zip`. Registry dependency wheels come from `uv.lock` and are checked against their published hashes. Conric is built from its exact locked Git commit, recorded in `SOURCE.txt`; both locally built project wheels and every registry wheel have their byte hashes recorded in `requirements-wheels.txt` and the printed list. The archive's timestamps are fixed; identical source bytes and build inputs give identical output bytes. Only tracked guides and license files go into it. `dist/` is never committed.
- **Record.** The builder prints a SHA-256 for each wheel and for the ZIP. Keep that list, with the version and the commit, in the local release evidence. It matches a bundle in hand against the Windows workflow's list wheel by wheel. The project's own wheel matches only if both were built on the same kind of system (see State).
- **Proof.** On every push, the Windows workflow builds the bundle and installs it with no package index. It then runs `doctor`, `inspect` and `render`, installs the qualified engines, runs the tests with no skips allowed, and converts the fixtures. A trial on the target machine is the owner's acceptance, recorded in `user-actions/`. An agent never claims it.
- **Distribution.** The Windows ZIP is a standard asset of every release under the 2026-11-04 standard-contents ruling above, continuing the 2026-11-02 established-distribution disposition for an unchanged bundled runtime. Historical sharing records remain historical; actual technical qualification governs each release's asset.
- **Source closure.** `lib/windows-release-sources.json` records the reviewed native wheel identities, exact source/notice materials and observed native versions. A pending declaration refuses release assembly/retention. The declaration is a technical disposition, not authentication or a grant of a Microsoft license. Corresponding source includes native libraries and build material where their licenses require it; Python sdists alone are not assumed sufficient. Preserve original wheel notices and add any evidenced correction, retaining both provenance and exact material hashes. Preserve applicable component terms and established distribution decisions. Do not require a newly inferred entitlement for an identical already-approved runtime solely to populate this declaration; material source/notice changes still require actual qualification. The v0.2.4 disposition and its v0.2.5 continuation are recorded above.
- **Pipeline.** The existing Windows workflow retains measured reports on ordinary pushes. A published-release event or `workflow_dispatch` with an existing `release_ref` additionally assembles the source-closed ZIP, freshly installs that actual ZIP offline with hashes, checks dependencies/doctor, and completes native/OCR conversions before retaining `windows-release-zip`. It uses the existing read-only repository token; it does not add a publication grant. The standard owner-authorized CLI publication route is documented in [Windows release procedure](../WINDOWS-RELEASE.md).
- **Current backfill.** v0.2.4's source/tag and existing project wheel/source archive remain immutable. Release tooling outside `project/` may produce the additional ZIP from the exact tagged project content, with the tooling revision/content identity recorded separately. No project edit or retag is implied. The original discarded CI bundle is not claimed recovered; a new exact-source build receives its own hash and real Windows qualification. Target-desktop human acceptance remains separate from hosted x64 CI and any ARM64 Parallels emulation coverage.

## State as of 2026-10-16

- **0.1.0:** tag `v0.1.0` at `a2b140a4eda87b4e6cb5925ba5e605031890fb31`. GitHub release published on 2026-10-01 with the wheel and source archive. No Windows bundle existed.
- **0.2.0:** tag `v0.2.0` at `1fc89991063d29c91f9c96e83d73307b5989d3c2`; no GitHub release.
  - `project/docs/RELEASE.md` records that 0.2.0 has not been through release preparation.
  - User actions `misty-hyena` and `spotted-seagull` block it.
  - Commits after the tag changed the project while still calling it 0.2.0. On 2026-10-15 those changes became 0.2.1, so 0.2.0 again names only the tagged code.
- **0.2.1:** tag `v0.2.1` at `963396fbe51255dd0ed761b6f4c16e2ce8181942`, created on 2026-10-16 on the owner's instruction after qualification on that commit; no GitHub release.
  - Gates: full gate and both workflows passed.
  - Builds: wheel and source archive rebuilt byte-identically from the source archive.
  - macOS (arm64): a fresh locked install ran native and OCR jobs with page text identical to the source tree.
  - Linux: a fresh locked install in a disposable Ubuntu 24.04 arm64 container, with Tesseract 5.5.2 built from source, ran the same jobs. Native and `Fake_Doc_watermarked.pdf` pages are identical to macOS. `Fake_Math_Doc_watermarked.pdf` pages 1 and 3 differ, the same pages that differ on Windows.
  - Windows bundle: built from the tagged tree, rebuilt byte-identically, and handed to the owner. Its 29 dependency wheels match the Windows workflow's list for that commit. Its Vellric wheel does not: the copy built on Windows differs from the macOS build.
  - The same user actions block its release.

## Open decisions (owner)

1. Whether 0.2.0 is published from its existing tag, and when 0.2.1 gets a GitHub release.
2. Whether a release is recorded in `log/entries/`. No release has been so far.
3. Historical sharing decision resolved by the 2026-11-02 instruction above; exact binary source/notice/redistribution closure remains an executable preparation obligation, not an inferred waiver of third-party terms.
4. Whether the locally built Vellric and Conric wheels must build byte-identically on every system. The likely cause of the Windows difference is unconfirmed: license and notice files have no fixed line ending in `.gitattributes`, so a Windows checkout may give them CRLF.
