# Vellric 1.0.1

This patch confines temporary script environments and test traces to the repository test run. It preserves the 1.0.0 configuration, command interface, page citations and document bundle format. The standard package pins Conric 1.0.0 at its release commit. The Windows ZIP uses the official Conric 1.0.0 wheel with SHA-256 `479cdc354c9fc2ccee76927dea99e60b3ca1e454274074e046079e5b0772bb9c`. Both documented offline installation commands remain supported.

Release qualification covers explicit configuration, native PDF extraction, physical page citations, OCR and the offline Windows bundle. Cloud vision remains off by default and unqualified. Human desktop acceptance remains open.

## Vellric 0.2.6 configuration, brokered vision and Windows cleanup (historical)

This version runs the conversion workflow from explicit configuration: a Conric `--config` file sets conversion, OCR, resource limits, diagnostics and child paths, with explicit CLI values taking precedence. Bedrock vision gains three selectable transports (bearer, SigV4 and a caller-supplied broker command that receives only named inherited descriptors), and no transport falls back to another; the broker command transport requires POSIX process supervision and is refused on Windows. The broker's cleanup no longer calls the POSIX-only `os.getsid` on Windows, where that call replaced the broker's own error; on Windows it ends the broker leader, the only process the call owns, and on POSIX it keeps observing and killing the broker's process group. The runtime dependency closure is unchanged; the optional `bedrock` extra installs botocore 1.44.4 separately. The Windows bundle now carries Conric's official v0.1.0 release wheel, built from the same locked commit and pinned by its hash, instead of a wheel built from that commit on the build machine, whose bytes depended on the machine's Git checkout.

For release-policy qualification item 5, the advertised 0.2.6 capabilities are explicit configuration, physical PDF citations, native extraction, OCR and the offline Windows bundle. The vision pass stays off by default; cloud-vision human acceptance remains OPEN and UNQUALIFIED and outside this release's advertised scope, no provider was called during verification, and no earlier exception is invoked.

## Vellric 0.2.5 Windows offline-install release preparation (historical)

This version corrects offline installation of the Windows bundle. From 0.2.2 to 0.2.4 the bundle's Vellric wheel named Conric by its exact Git source, so a resolving `pip install --no-index --find-links wheels "vellric[ocr]==X"`, the command bundles up to 0.2.1 documented, tried to clone Conric from GitHub and failed on a machine without GitHub access. The bundle builder now rewrites only that one requirement in the bundle's copy of the Vellric wheel to `conric==0.1.0` and updates the wheel's RECORD, so every documented offline command finds the bundled Conric wheel. PDF processing, output, dependencies and notices are otherwise unchanged from 0.2.4; the project wheel differs only by version and documentation, and the source archive additionally carries `packaging/`, so the Windows ZIP's corresponding source includes the builder that rewrites the bundled wheel. The Windows workflow additionally installs the bundle with that resolving command, with pip's cache disabled and Git forbidden from using any transport, which fails for a bundle whose Vellric wheel still names a Git source.

For release-policy qualification item 5, the advertised 0.2.5 capabilities remain physical PDF citations, native extraction, OCR and the offline Windows bundle. Cloud-vision human acceptance remains OPEN and UNQUALIFIED and outside this release's advertised scope; no earlier exception is invoked.

## Vellric 0.2.4 page-anchor release preparation (historical)

This version adds standard exact-PDF/physical-page citations and the [consumer mapping](PAGE-CITATIONS.md), with bundle envelope 1.1. Native/OCR fidelity, provider/network policy and watchdog behavior are unchanged. Publication requires the exact candidate's normal gates, CI, isolated installs, license and reproducibility checks; matching public release notes record actual outcomes. Cloud-vision human acceptance remains OPEN and UNQUALIFIED and is outside this release's advertised capabilities. Earlier one-release exceptions do not transfer.

## Current human-check applicability

For release-policy qualification item 5, the advertised 0.2.4 capabilities are physical PDF citations, native extraction and OCR. The pending vision action blocks releases advertising the vision pass; that capability remains OPEN and UNQUALIFIED and is outside this release's advertised scope. Existing optional command reference and explicitly historical records do not establish current cloud-vision acceptance. This release invokes no earlier cloud-vision exception and closes no provider criterion. Matching public notes and packaged notices must retain this scope; advertising cloud vision would require its own satisfied acceptance dependency.

## Historical preparation records

# Local release preparation

This record, [RELEASE-PREPARATION.md](RELEASE-PREPARATION.md) and [DOCUMENTATION-AUDIT.md](DOCUMENTATION-AUDIT.md) describe the 0.1.0 candidates and the evidence gathered for them. Version 0.2.0 adds the vision-model pass and Windows support; 0.2.1 runs OCR engines in their private folder on every platform and documents that artifact text is untrusted. Neither has been through this preparation; its commands are the same with the version number changed.

Vellric 0.1.0 and Drawbridge 0.1.0 are prepared as local standalone release candidates. Vellric is AGPL-3.0-only; Drawbridge remains MIT. That original preparation used a fresh audited history. Current delivery preserves the existing public history and qualifies subsequent commits and artifacts in coordinated order. Live consumer changes remain separate.

The concrete source/NOTICE/dependency inventory, locked build/install commands, output/privacy audit and publication/consumer sequence are in [RELEASE-PREPARATION.md](RELEASE-PREPARATION.md). Package source includes the dependency lock and exact build constraints. Project wheels contain their own source and notices; dependencies/engines install independently. Local companion evidence retains upstream source archives and actual qualified dependency notices/hashes. A future bundled binary/container offering would require its own matching source/build/NOTICE closure; no such artifact is proposed here.

Unchanged native/OCR output is established by the preserved 27-page public parity, synthetic expected text and word goldens. The two image samples retain exact text; their confidence and one corrected rotation metadata value are documented. There is no new qualified text difference requiring owner readability judgment and no blanket perceptual-approval hold. Optional visual review remains available.

The original implementation review, local integration review/dispositions and earlier Linux qualification remain separate historical evidence in [QUALIFICATION.md](QUALIFICATION.md) and [INTEGRATION-QUALIFICATION.md](INTEGRATION-QUALIFICATION.md). Final package/install audit receipts and full-gate receipts own release-preparation results. This preparation adds build/version/notice/docs material without changing extraction algorithms or weakening existing tests.

Version 0.2.2 uses the Git-aware preparation route in [RELEASE-PREPARATION.md](RELEASE-PREPARATION.md). Its wheel/source release is scoped to qualified Conric, native and OCR use after all mandatory gates pass. Cloud-vision human acceptance stays OPEN and UNQUALIFIED; Windows desktop acceptance and external binary bundle distribution remain separate. The matching GitHub release records exact source, CI, install and reproducibility results.

Version 0.2.3 corrects Darwin resident-memory observation using native libproc, with unchanged Linux/Windows observers and provider/network policy. The watchdog retains sampled memory/disk/deadline enforcement and process-group cleanup; it is not a hostile-input sandbox. Matching release notes record exact source/artifacts, CI, installed native/OCR results and target-specific caller-profile qualification. Nested caller-profile execution could not be qualified inside the development harness; that coverage gap is distinct from any separately measured target result. Cloud-vision human acceptance remains OPEN and UNQUALIFIED. The immutable v0.2.2 release remains preserved.
