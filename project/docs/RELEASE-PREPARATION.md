# Prepared standalone release route

## Current 1.0.1 scope

Version 1.0.1 fixes test storage cleanup and keeps the 1.0.0 Python and command interfaces, configuration and PDF bundle format. Use the exact Conric 1.0.0 Git commit in the project and its published wheel in the Windows bundle. Verify that every dependency wheel, native library and notice matches 1.0.0. Keep cloud vision outside the qualified scope.

## 0.2.6 scope (historical)

Version 0.2.6 adds explicit conversion configuration through a Conric `--config` file, selectable Bedrock vision transports and a broker cleanup that keeps the broker's own error on Windows; see [RELEASE.md](RELEASE.md). The project wheel and source archive keep the exact Git-sourced Conric requirement, and their build and locked-install route below is unchanged apart from the version.

## 0.2.5 scope (historical)

Version 0.2.5 changes only the Windows bundle's copy of the Vellric wheel, which names Conric by version so that the bundle installs with no Git or network access; see [RELEASE.md](RELEASE.md). The project wheel and source archive below keep the exact Git-sourced Conric requirement, and their build and locked-install route is unchanged.

## 0.2.4 contract and version scope (historical)

Version 0.2.4 provides standard physical PDF citation anchors and the [1.0 citation contract](PAGE-CITATIONS.md) inside complete-bundle envelope 1.1. The current release policy requires a new immutable X.Y.Z and exact qualified tag/artifacts; it does not assign compatibility classes to patch/minor increments. The still-unamended pre-stable development regime explicitly permits direct schema replacement. Therefore this version is a permitted project version, not a claim of backward-compatible SemVer behavior. Existing 1.0 bundles/amend bases refuse; consumers explicitly upgrade the independently installed executable/envelope and rerun from original PDF bytes. No legacy schema branch is added.

The current advertised scope is anchors, native PDF and OCR. Cloud-vision human acceptance stays OPEN and UNQUALIFIED; no prior one-release exception is inherited. Existing optional API documentation is reference material, not a new qualification or promotion. The historical sample viewer remains the 0.1.0 review, not a depiction of current anchor output. Runtime dependencies and licensing are unchanged; renderer/sanitizer/schema validators are dev-only and their binaries are not shipped in project artifacts. Matching release notes record actual gates, CI, installed-package and reproducibility results.

## Historical route and retained commands

As of 2026-10-21, preparation of the Conric-adopting candidate retains the existing audited public repository and its history. The initial 0.1.0 publication narrative below is historical and does not authorize recreating a repository or rewriting history. Current release qualification follows the release policy; source publication does not establish that tags, package assets, CI or human criteria have passed.

The local candidates are Vellric 0.1.0 (AGPL-3.0-only) and Drawbridge 0.1.0 (MIT). The owner selected Drawbridge 0.1.0 for its first public release; the public repository starts a fresh history; private development history remains separately retained. This preparation publishes nothing and changes no live consumer. The release route publishes each project wheel with its matching source archive, lock, build constraints and notices. Engines and Python dependencies install independently. The Vellric wheel contains Python source/docs/notices and no PDF-engine/OCR/codec/data binaries. There is no theoretical license-choice hold.

## Source and notices

Vellric source includes uv.lock, .python-version, exact six-package build-constraints.txt, all runtime source, tests, docs, NOTICE, full AGPL text and retained Drawbridge/Starter MIT grants. Hatchling is pinned to 1.32.4. The qualified dependency inventory is dependencies-qualified.json. The companion local evidence retains actual installed notices, exact source archives for all 34 distinct runtime dependency releases across both environments, six build-tool source archives, source URLs/hashes and qualified native/data identities. Upstream Python sdists are not asserted to contain every bundled native library's matching build source.

Those dependencies are not redistributed in the project wheel/source release route. A separately proposed wheelhouse/container would be a different artifact: its exact native build/source/license closure would need assembly before shipping it. This does not block the prepared standalone project artifacts. Drawbridge's source fixtures retain their explicit CC-BY-SA-4.0/IETF grants and full notices separately from its MIT runtime; fixtures are public and unmodified. Original attribution remains in tests/fixtures/MANIFEST.md.

## Reproducible build and locked installation

The original 0.1.0 evidence below remains historical. For the current Conric-adopting candidate, use this Git-aware installation route from extracted source, with Python 3.12+, uv and Git available. A VCS reference cannot be installed with registry `--require-hashes`; keep registry hash checks and install the exact exported Git reference separately.

```bash
uv lock --check
```

```bash
SOURCE_DATE_EPOCH=1609459200 uv build . --python 3.12 --build-constraints build-constraints.txt --out-dir dist
```

```bash
uv export --locked --no-dev --extra ocr --no-emit-project --format requirements-txt --output-file requirements-ocr.txt
```

```bash
python - <<'PY'
from pathlib import Path
lines = Path("requirements-ocr.txt").read_text().splitlines(keepends=True)
source = [line for line in lines if line.startswith("conric @ git+")]
assert len(source) == 1, "Expected the one locked Conric Git source"
Path("requirements-conric.txt").write_text("".join(source))
Path("requirements-registry.txt").write_text("".join(line for line in lines if line not in source))
PY
```

```bash
uv venv --python 3.12 /absolute/isolated/vellric-env
```

```bash
uv pip install --python /absolute/isolated/vellric-env/bin/python --require-hashes --no-deps -r requirements-registry.txt
```

```bash
uv pip install --python /absolute/isolated/vellric-env/bin/python --no-deps -r requirements-conric.txt
```

```bash
uv pip install --python /absolute/isolated/vellric-env/bin/python --no-deps dist/vellric-1.0.1-py3-none-any.whl
```

```bash
/absolute/isolated/vellric-env/bin/vellric doctor --json
```

Use the same fixed SOURCE_DATE_EPOCH for both builds. Omitting `--extra ocr` exports the native closure. The source archive itself can be installed with the matching requirements already present and `--no-deps`; its build is constrained by build-constraints.txt through uv's `--build-constraints` option. Full OCR additionally requires the qualified Tesseract 5.5.2, Ghostscript/preflight prerequisites and explicit actual tessdata directory; doctor validates those identities. Never silently substitute an unqualified engine version.

Drawbridge uses its own uv.lock and build-constraints.txt with the same build/install commands and drawbridge-0.1.0 wheel. Its plain runtime environment contains no PyMuPDF, fitz or Vellric module. Point DRAWBRIDGE_VELLRIC at the trusted separately installed executable. Preserve the inherited behavior identifier drawbridge-0.4.3-pymupdf-1.28.2/v1: it names the qualified processing baseline, independently of package release versions.

The release evidence records repeated wheel/sdist hashes from independent source copies and fresh native/full-OCR/runtime installations against the final full commit IDs. Corresponding source archives, package and privacy inventories, exact-tree gate receipts, doctor results and sample assertions live in the ignored the separately retained local qualification evidence companion bundle. Its final machine receipt owns executed outcomes; these instructions do not predict a gate result.

## Output and privacy review

Preserved public-fixture native bytes, OCR selection and coverage match on 27 pages. Synthetic native typography/word goldens, mixed rotated/stale scan recovery and the 59-line five-band scroll are exact. The image comparison additionally produced identical text for the sideways hearing photograph and two-column page. Image confidence scores differ slightly; the upright columns' rotation metadata is corrected from baseline 90 degrees to 0. The pdf_processor header and package-version metadata are intentional additions. These are recorded metadata differences, not unexplained readability changes. No new text difference in the qualified corpus requires owner judgment; no human perceptual acceptance is claimed or required as a blanket release hold. The concise review viewer presents originals, output and these differences for optional inspection.

The public repositories start with fresh single-root histories. Private development logs, execution traces and operator records are excluded. Audit every file in the exact sanitized trees, including methodology and tooling, before publication; prior private-history screening does not authorize historical disclosure. Project package inventories exclude private evidence, virtual environments and local credentials. Rebuild the artifacts from the final fresh public commits and verify the complete gates and isolated installs. Retain local private histories and records separately; canonical hosting may be recreated only under the owner’s explicit current authorization. Private operation records are never pushed into the fresh repositories.

## Coordinated publication and consumer transition

1. Publish Vellric with the requested fresh public history. Use the exact final tested full Vellric commit from release-receipt.json; verify that commit is reachable from the intended public ref before publishing Drawbridge 0.1.0 or telling consumers to use it. Preserve notices and offer the matching source archive beside the wheel. If any source/version changes, regenerate the artifacts and gates.
2. Publish the corresponding tested Drawbridge commit only after the Vellric ref/artifacts are reachable. Optional audio uses the publicly reachable Quillric source commit c48b76e522f4e677df9184a2e82469ddcdb9cee9 documented in Drawbridge INSTALLATION.md; Quillric 0.1.0 is absent from PyPI at preparation. This does not block the standalone core route. The existing Drawbridge remote is not modified during preparation.
3. With separate live-consumer authorization, install Vellric independently in staging, verify doctor/schema/behavior/engine/data identities and configure DRAWBRIDGE_VELLRIC, CPU capacity and measured input/page/memory/deadline limits. Record both full commits and artifact hashes. Invalidate affected conversion caches explicitly and prove representative native/mixed/blocked/large inputs before changing stores.
4. Existing consumers that own PyMuPDF objects retain their own dependency obligations and the real PDF_LOCK/pdf_locked exports. Migrate their concrete native-object callers separately before removing those dependencies; audit each consumer distribution. The exact local consumer inventory/transition sequence is retained in the release companion evidence. No live installation/store/AWS change follows from these local candidates.
5. Production sizing, additional target architectures/languages and hard host/container containment remain deployment qualification. They do not block the qualified local standalone release route. The process watchdog is not a hostile-document sandbox; forced supervisor termination remains a documented containment limitation.

## v0.2.2 scoped release authority (2026-10-21)

As of 2026-10-21, the operator approved v0.2.2’s `vellric-0.2.2-py3-none-any.whl` and `vellric-0.2.2.tar.gz` for qualified Conric, native and OCR use, conditional on every other mandatory release gate passing. **Cloud-vision human acceptance remains OPEN and UNQUALIFIED.** This one-release exception does not close the real-provider tests, authorize provider calls or credentials, qualify cloud-vision output, or permit Windows binary distribution. The exact owner ruling is recorded in `policies/releases.md`; retain this qualification limit in the GitHub release notes.

Version 0.2.3 is the bounded macOS compatibility correction for the Conric integration. Before tagging, qualify the exact final wheel on the intended caller target with synthetic PDF success, actual memory enforcement and network-negative controls under its unchanged profile. A nested profile could not be executed inside the development harness; preserve that coverage gap independently of target results. Record exact target artifact hashes and installed interfaces, then complete the normal exact-commit CI, platform installs, reproducibility, license and publication checks. Keep cloud-vision acceptance OPEN and UNQUALIFIED, and distribute only the project wheel/source archive. Candidate wording has been reconciled for this route; any further source or packaged notice change renews artifact hashes and the affected qualification. The historical v0.2.2 exception remains specific to that earlier release.
