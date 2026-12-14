---
description: Repository-specific guidance for GitHub Copilot
---

# Airspace repository instructions

## Airspace data

* Follow [CONTRIBUTING.md](../CONTRIBUTING.md) for the project scope, inclusion
  rules, source of truth, and contribution process.
* Make manual airspace data changes in `france-exp.txt`; the other published
  airspace files are generated. Do not manually synchronize generated outputs.
* Preserve OpenAir Extended syntax, altitude references, activation information,
  and unrelated airspace records. Change coordinate order only when the
  correction requires it. Use authoritative sources for operational changes
  and cite them when available.
* For invalid geometry, identify the actual crossing and make the smallest
  supported correction. Do not use a convex hull or simplify a boundary merely
  to make validation pass. If the intended boundary is unclear, report the
  uncertainty rather than inventing coordinates.

## Validation

* Validate changes to `france-exp.txt` with the branch workflow described in
  [CONTRIBUTING.md](../CONTRIBUTING.md). Report any failures or unavailable
  validation.
* When asked to validate `france-exp.txt` locally, run this command from the
  repository root in PowerShell. It requires a built `openaip-openair-parser`
  checkout and writes `out.txt`. If that file already exists, ask before
  overwriting it.

  ```powershell
  node .\openaip-openair-parser\dist\cli.js --input-filepath .\france-exp.txt --validate --output-filepath .\out.txt --version 2.0 --warn-if-expired
  ```

* `npm run validate-openair` validates `france.txt`, not `france-exp.txt`.
  `src/validate-openair.sh` targets `france-exp.txt` but requires a built
  `openaip-openair-parser` checkout and writes `france.geojson`; avoid
  overwriting existing generated data when validating.
