# Vellric

Vellric inspects PDFs, preserves exact native text, recovers scans at four rotations, and exports optional native Markdown, page images and layout artifacts. Each CLI invocation owns one complete document job and publishes an inspectable bundle atomically. It requires no Drawbridge, account credentials or model provider.

The current candidate is **1.0.1**, licensed **AGPL-3.0-only**. Public source history retains its audited root and subsequent qualified commits. Original MIT grants and dependency notices are retained.

Version 1.0.1 cleans up temporary script environments and traces when repository tests finish. It preserves existing PDF output, configuration, page citations and offline installation commands. It pins the stable Conric 1.0.0 release. The Windows ZIP includes its official wheel. Cloud vision remains off by default and unqualified.

Version 0.2.6 added explicit configuration of conversion, OCR, resource limits and child paths through a Conric `--config` file (explicit CLI values take precedence), and selectable Bedrock vision transports: bearer, SigV4 and a caller-supplied broker command that receives only named inherited descriptors. No transport ever falls back to another. Linux arm64 offline installation is documented in [LINUX-ARM64-OFFLINE.md](project/docs/LINUX-ARM64-OFFLINE.md). Vision remains off by default; cloud-vision human acceptance remains OPEN and UNQUALIFIED, and no provider was called during verification.

Version 0.2.5 fixes offline installation of the Windows bundle. From 0.2.2 to 0.2.4 the bundle's Vellric wheel named Conric by its GitHub source, so the shorter `--find-links` install command that earlier bundles gave tried to clone Conric and failed where GitHub is unreachable. The bundle's Vellric wheel now names Conric by version, and pip takes it from the bundle. The source archive now also carries the bundle builder. PDF processing, output and the standalone wheel are otherwise unchanged from 0.2.4.

Version 0.2.4 adds standard citable physical PDF page anchors and a versioned per-page mapping for independent consumers. It retains exact native/OCR text, sampled memory/disk/deadline guards and caller-owned network containment. The bundle envelope is now vellric.document/1.1. See the [page-citation guide](project/docs/PAGE-CITATIONS.md) for reconstruction and renderer limits; cloud-vision human acceptance remains OPEN and UNQUALIFIED and is not advertised or qualified by this release.

This version pins public MIT-licensed Conric 1.0.0 for [composed configuration](project/docs/CONFIGURATION.md). The source integration is public. A tagged release requires exact-commit public CI, Windows bundle qualification and the other [release checks](policies/releases.md); the matching GitHub release records the observed results.

Historical v0.2.2 ruling: as of 2026-10-21, the operator approved v0.2.2’s `vellric-0.2.2-py3-none-any.whl` and `vellric-0.2.2.tar.gz` for qualified Conric, native and OCR use, conditional on every other mandatory release gate passing. **Cloud-vision human acceptance remains OPEN and UNQUALIFIED.** This one-release exception does not close the real-provider tests, authorize provider calls or credentials, qualify cloud-vision output, or permit Windows binary distribution.

## Quick start

With Python 3.12+, uv and Git access to the public dependency, from the directory containing the locally built candidate wheel:

```bash
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python ./vellric-1.0.1-py3-none-any.whl
.venv/bin/vellric --version
.venv/bin/vellric doctor --json
.venv/bin/vellric convert input.pdf --ocr never --structure native --out converted --status-json
```

`input.pdf` is your local PDF. `converted` must not exist. The result retains exact text in per-page artifacts; document.md is the reader view. Native-only conversion truthfully lists scan pages still requiring OCR. For scan recovery, install the OCR extra and qualified system engines as described in the installation guide, then omit `--ocr never`.

## Guides

- [Installation and platform prerequisites](project/docs/INSTALLATION.md)
- [Worked self-contained examples](project/docs/EXAMPLES.md)
- [CLI, artifacts, limits and configuration](project/docs/CLI.md)
- [Troubleshooting and typed failures](project/docs/TROUBLESHOOTING.md)
- [Licensing, source and notices](project/docs/LICENSING.md)
- [Drawbridge boundary](project/docs/INTEGRATION.md)
- [Release build and coordinated publication](project/docs/RELEASE-PREPARATION.md)

## Repository development

The package lives in project/. The repository retains the Starter methodology, proof estate, skills, policies and tooling; they are not removed from the public source tree. [AGENTS.md](AGENTS.md), [plan](plan/INDEX.md), [policies](policies/README.md), [provenance](THIRD_PARTY.md) and the [seed brief](briefs/BRIEF.md) explain that workspace.

```bash
./bin/setup
./bin/python -m vellric doctor --json
./bin/test project/tests
./bin/check all
```

Linux arm64 and macOS are qualified on public/synthetic English fixtures. Read the [qualification scope](project/docs/QUALIFICATION.md) and [integration results](project/docs/INTEGRATION-QUALIFICATION.md). Full gates, license/source notices and independent review evidence remain part of delivery. No model/layout stack or provider service is required for PDF work.
