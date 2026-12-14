---
tags: [releases, npm, ci, packaging, typescript]
---

# npm can list a platform package before its tarball downloads

Right after `release.yml` publishes, npm can list a platform engine package (it appears in `npm view`, with a
`time` entry) while `https://registry.npmjs.org/@jumppad-labs/<pkg>/-/<pkg>-<version>.tgz` still returns 404.
`npm install xcl-lang@<version>` then succeeds but silently skips that optional dependency
(`npm ls` shows `UNMET OPTIONAL DEPENDENCY`), so the release's install check for that platform polls
("... are not both on npm yet, waiting") and fails with "xcl-lang@<version> did not install with its engine".

Seen 2026-11-20 on xcl-lang v0.2.0: `@jumppad-labs/xcl-lang-linux-x64-gnu@0.2.0`. The publish job logged
`+ @jumppad-labs/xcl-lang-linux-x64-gnu@0.2.0` at 10:33. npm's `time` recorded 10:43, and the tarball served
from about 10:48. The other seven platform tarballs served straight away. It happened again on the next release: v0.2.1's `@jumppad-labs/xcl-lang-win32-arm64` (the
"Install check windows-11-arm" job). It is a different platform each time, so expect it on any release.

**How to apply:** when an install check fails like this after a successful publish, check the tarball URL with
`curl -o /dev/null -w '%{http_code}'`. A 404 means npm is still processing the file, not that the build is broken.
Once it returns 200, re-run only the failed jobs (`gh run rerun <id> --failed`). Never republish or unpublish: the
version already exists and its integrity is fixed.

