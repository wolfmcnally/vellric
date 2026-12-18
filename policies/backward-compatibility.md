# Policy: Backward compatibility

Vellric has shipped. The operator ended greenfield development with 0.2.6 as the baseline, including earlier supported callers, data and upgrade paths. Carry that contract forward with each release.

Preserve the Python and command interfaces, PDF processing, configuration, output formats, error behavior, installation and offline distribution. Keep documented defaults and machine-readable results stable. A bug fix must maintain compatibility. Prefer additive changes and simplify private implementation details where no supported behavior depends on them.

Exercise affected callers and supported saved data from a released version or a faithful fixture. Verify results, including reopening and recovery where relevant. Never discard or silently reinterpret operator data.

An incompatible change requires an explicit operator decision on scope and timing before implementation. Document affected versions, caller changes, data preservation, recovery and verification in a transition plan. Use a new major version for breaking changes to a stable public contract. This rule does not revive previously unsupported formats.
