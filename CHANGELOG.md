# Changelog

All notable changes to this project will be documented in this file.

Versions before 0.3.0 are not recorded here.

## [0.3.0] - 2026-12-24

### Breaking Changes

- Python 3.12 or later is required. 0.2.6 also allowed 3.10 and 3.11

### Dependencies

- Require `scrapling>=0.5.4`, which no longer uses `orjson`. orjson 3.13.0, the
  latest release, has four open advisories, one of them critical, and no fixed
  version (as of 2026-12-24)
- Raise minimum versions past published advisories:
  - `mcp>=2.2.0`: six, three of them high (CVE-2026-59951, CVE-2026-109527,
    CVE-2026-115563, CVE-2026-116684, CVE-2026-116685 and CVE-2026-116686)
  - `lxml>=6.1.0`: CVE-2026-41066, high. Scrapling 0.5.4 itself needs 6.2.0 or
    later, so installs get at least that
  - `soupsieve>=4.1.6`: fifteen, four of them high. Five have public CVE records
    (CVE-2026-126189 to CVE-2026-126193); the rest are only in the project's own
    advisory list
  - `starlette>=1.11.2`: four, one of them high (CVE-2026-152758,
    CVE-2026-155725, CVE-2026-155940 and CVE-2026-156195)
  - `python-multipart>=0.0.36`: three (CVE-2026-149228, CVE-2026-154331 and
    CVE-2026-154999)
  - `opentelemetry-api>=1.45.2`, a new minimum for an indirect dependency:
    CVE-2026-114603 and CVE-2026-126360
  - `httpx2>=2.18.0`, a new minimum for an indirect dependency: CVE-2026-132651,
    CVE-2026-140868 and CVE-2026-142020

### Behavior

- Scrapling no longer sends a Google `Referer` header by default. Some sites may
  respond differently
- The two tools, their parameters and their output format are unchanged

### Migration

- Upgrade the tool, then run Scrapling's installer again, even if you have run
  it before:

  ```bash
  uv tool upgrade scrapling-fetch-mcp
  "$(uv tool dir)/scrapling-fetch-mcp/bin/scrapling" install --force
  ```

  A new Scrapling release can need newer browser files, and without them
  `stealth` and `max-stealth` fail with `Executable doesn't exist`. Without
  `--force`, Scrapling can report that everything is already installed and skip
  the download
- If the tool was installed on Python 3.10 or 3.11, a plain upgrade will not
  move to 0.3.0. Use this as the first command instead:

  ```bash
  uv tool upgrade --python 3.12 scrapling-fetch-mcp
  ```
