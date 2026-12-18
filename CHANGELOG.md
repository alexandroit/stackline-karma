# Changelog

## 2.0.0 - 2026-12-18

- File matching uses `glob` 14.0.9 (CVE-2026-144291, CVE-2026-137196) instead of glob 7, which has no fixed release; temp-folder cleanup uses Node.js `fs.rm` instead of `rimraf` 3. On macOS and Windows, wildcard patterns now match case-insensitively by default (details in UPSTREAM.md).
- `socket.io` is raised to `^4.8.4`, so fresh installs resolve `engine.io` 6.6.13 (CVE-2026-137200, CVE-2026-144306) and `ws` 8.23.3 (CVE-2026-140009).
- Development dependencies moved to fixed releases: `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 13).

## 1.0.4 - 2026-11-04

- Correct the current package version and installation examples in the published README.
- Reject stale README version claims in the packed artifact before npm publication.

## 1.0.3

- Refresh locked dependencies and constrain affected modern glob/minimatch versions.
- Use patched Node.js in CI and publication, and record raw audit findings separately from the reviewed registry-cache false positive.

## 1.0.0

- Start Stackline maintenance of the documented upstream API.
- Preserve and verify published runtime files and TypeScript declarations.
- Run upstream functional suites against both source and the final package.
- Publish the reviewed CI artifact through GitHub Actions with provenance and immutable release evidence.
- Modernize the complete server, browser and end-to-end harness; retain the original functional scenarios.
- Rebuild browser assets with esbuild, removing an unnecessary vulnerable cryptographic browser shim from development dependencies.
- Resolve patched compatible runtime dependencies and explicitly document inherited transitive deprecation warnings outside the requested direct-package scope.

- Exclude the upstream incidental local build log from the published files.

- Treat shell-completion input as a literal prefix and reject non-HTTP(S) return URLs even when a configured pattern is permissive. Keep the operator-controlled return URL allowlist for HTTP(S) navigation.
