# Changes in node-red-contrib-canal

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

- Docs: link to the documentation at the top of the README
- No changes since the last release.

## v1.0.22 - 2026-12-01

- Help text shows the VSCP JSON event schema for VSCP input and output.
- node-vscp ^1.3.3: VSCP events in JSON string form are accepted as input
  (they failed in `setFromString()`), and output events serialize to the VSCP
  JSON event schema with `timestamp_ns` as a hex string.

## v1.0.21 - 2026-12-01

- Dependencies updated to node-canal ^1.0.17 and node-vscp ^1.3.1.
- Excluded local .codacy config from the npm package and git.
- Removed unused vulnerable lodash dependency.
- Updated dependencies.

## v1.0.20 - 2026-01-27
- Updated dependencies (99f997d)
