# Versioning Strategy

This document describes the versioning strategy for the site-calc monorepo, ensuring client-server compatibility across all packages.

## Overview

All packages in the monorepo follow **Semantic Versioning (SemVer)** with a **Minor Lock** rule for client-server compatibility.

### Packages

| Package | PyPI Name | Location |
|---------|-----------|----------|
| Core Library | `site-calc-core` | `site_calc/` |
| Server | `site-calc-server` | `server/` |
| Investment Client | `site-calc-investment` | `client-investment/` |
| Operational Client | `site-calc-operational` | `client-operational/` |

---

## Version Format

```
MAJOR.MINOR.PATCH
```

- **MAJOR**: Breaking changes, incompatible API changes
- **MINOR**: New features, backward-compatible API additions
- **PATCH**: Bug fixes, backward-compatible patches

---

## Compatibility Rule: Minor Lock

**Rule: Client MAJOR.MINOR must match Server MAJOR.MINOR. Patch can differ.**

### Compatibility Matrix

| Client | Server | Compatible? |
|--------|--------|-------------|
| 1.2.3  | 1.2.7  | YES |
| 1.2.3  | 1.3.0  | NO |
| 1.3.0  | 1.2.5  | NO |
| 2.0.0  | 1.9.9  | NO |

### Why This Approach

1. **Balances simplicity and flexibility** - Patch releases are independent
2. **Matches API versioning** - Client 1.x works with `/api/v1/`
3. **Supports submodule workflow** - Each package can have independent patches
4. **Clear upgrade path** - Minor/major bumps require coordinated release

---

## Version Sources

Each package maintains version in two locations that MUST be synchronized:

1. **`pyproject.toml`** - Package metadata version
2. **`__init__.py`** - Runtime version (`__version__`)

---

## Version Validation

### Client-Side Validation

Both clients (`InvestmentClient` and `OperationalClient`) perform automatic version checking:

```python
client = InvestmentClient(base_url="...", api_key="inv_...")
# On first API call, client fetches /health and compares versions
# Warning emitted if MAJOR.MINOR mismatch detected
```

### Server-Side Version Info

The server exposes version information:

**Health Endpoint Response:**
```json
{
  "status": "healthy",
  "version": "1.5.4",
  "api_version": "1.5",
  "features": ["planning_timezone"],
  "environment": "production",
  "timestamp": "2026-11-30T12:00:00"
}
```

**Response Headers:**
```
X-API-Version: 1.5
```

### Capability Features (API 1.5+)

A matching MAJOR.MINOR does not prove that a server implements every request option of that minor line: within 1.5, server builds that report the same `version` differ (see the 1.5.2 row below). Since server 1.5.3 the health response therefore also lists `features`. `planning_timezone` means the server honours `timespan.timezone` and returns result `timespan` metadata (API spec section 2.1.1). Investment client 1.5.5 refuses to submit planning jobs to a server whose health response lacks that feature; it checks once per client instance, so create a new client after a server upgrade.

---

## Version Bumping

Use the `bump_version.py` script to manage versions across all packages.

### Commands

```bash
# Check current versions
python scripts/bump_version.py --check

# Preview changes (dry run)
python scripts/bump_version.py minor --dry-run

# Bump all packages to next minor version
python scripts/bump_version.py minor       # 1.0.0 -> 1.1.0

# Bump all packages to next major version
python scripts/bump_version.py major       # 1.0.0 -> 2.0.0

# Bump specific package patch version
python scripts/bump_version.py patch server     # server: 1.0.0 -> 1.0.1
python scripts/bump_version.py patch core       # core: 1.0.0 -> 1.0.1
python scripts/bump_version.py patch investment # investment: 1.0.0 -> 1.0.1

# Bump all packages patch version
python scripts/bump_version.py patch
```

### Rules Enforced

- **Minor/Major bumps**: MUST update ALL packages (enforces MAJOR.MINOR sync)
- **Patch bumps**: Can update individual packages or all packages

---

## Version Validation Script

Use `check_versions.py` to validate version consistency:

```bash
# Check and display version status
python scripts/check_versions.py

# Quiet mode (exit code only, for CI)
python scripts/check_versions.py --quiet
```

**Exit Codes:**
- `0` - All versions valid and in sync
- `1` - Version mismatch or validation error

---

## CI/CD Integration

### Pre-Commit Hook

Add to `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: local
    hooks:
      - id: check-versions
        name: Check package versions
        entry: python scripts/check_versions.py --quiet
        language: system
        pass_filenames: false
        always_run: true
```

### GitHub Actions

```yaml
- name: Verify versions
  run: python scripts/check_versions.py

- name: Check version sync
  run: |
    if ! python scripts/check_versions.py --quiet; then
      echo "Version mismatch detected!"
      exit 1
    fi
```

---

## Release Process

### Minor/Major Release (Coordinated)

1. Decide on new version (e.g., `1.1.0`)
2. **Update changelogs:**
   - `client-investment/CHANGELOG.md`
   - `client-operational/CHANGELOG.md` (if applicable)
   - `site_calc_docs/VERSIONING.md` version history table
3. Run version bump:
   ```bash
   python scripts/bump_version.py minor
   ```
4. Run tests:
   ```bash
   cd site_calc && uv run pytest tests/
   cd client-investment && uv run pytest tests/
   cd server && uv run pytest tests/
   ```
5. Commit and tag:
   ```bash
   git add -A
   git commit -m "chore: Bump version to 1.1.0"
   git tag v1.1.0
   git push && git push --tags
   ```
6. Deploy server with new version
7. Publish client packages to PyPI

### Patch Release (Individual)

1. Apply bug fix to specific package
2. Bump patch version:
   ```bash
   python scripts/bump_version.py patch server
   ```
3. Run tests for affected package
4. Commit and deploy

---

## Troubleshooting

### Version Mismatch Warning

If you see:
```
UserWarning: Client version 1.0.0 (API 1.0) may not be compatible with server API 1.1.
Consider upgrading.
```

**Resolution:**
- Upgrade client: `pip install --upgrade site-calc-investment`
- Or downgrade server to match client version

### pyproject.toml and __init__.py Mismatch

If `check_versions.py` reports mismatch between files:

```bash
# Fix by running bump_version
python scripts/bump_version.py patch <package-name>
```

Or manually ensure both files have the same version.

---

## Current Versions

| Package | Version | Tag | Registry |
|---------|---------|-----|----------|
| Core Library | 1.5.x | - | private (not published; versioned with the server line) |
| Server | 1.5.4 | - | - |
| Investment Client | 1.5.5 | v1.5.5 | PyPI |
| Operational Client | 0.6.0 | - | own versioning line, decoupled from the minor lock (latest PyPI release: 0.1.0) |

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.5.5 | 2026-09-12 | Investment client only: sends the explicit IANA planning timezone and reads result `timespan` metadata; requires a server advertising the `planning_timezone` health feature (server 1.5.3+, deploy it first); DST-correct time spans and `for_fixed_years` / `for_calendar_years` helpers (`for_years` deprecated); decomposed, auto and default strategies send `abs_gap` 100 EUR when it is omitted and reject values below 1 EUR; stored failure codes and messages surfaced through polling |
| 1.5.4 | 2026-09-11 (client), 2026-09-15 (server) | Server: `exclusive_with` pairs supported under `strategy: "decomposed"` -- every returned schedule respects the direction rule, and a solve that cannot close the gap finishes with `termination_reason: "integer_recourse_stalled"`, `solver_status: "Feasible"`, `is_optimal: false` (or fails with `OPTIMIZATION_FAILED` if it has no complete schedule yet); no request change. Investment client: `strategy`, `abs_gap` and `soc_boundary_policy` controls, storage `initial_soc_basis` / `soc_anchor_indices`, objective bounds and strategy diagnostics in results; Python leaves `mip_gap` unset unless given (the MCP tool keeps 0.01) |
| 1.5.3 | 2026-09-08 (client), 2026-09-12 (server) | Server: optional `timespan.timezone` (IANA planning calendar for monthly SOC boundaries, decomposition and default reservation billing; omission deprecated and kept as legacy UTC), result `timespan` metadata (`timezone`, `timezone_source`, `timezone_rules_sha256`), `planning_timezone` in `GET /health` features, stricter timespan validation (aware, positive, whole-interval spans; offsets must match the named zone; incompatible reservation billing timezones rejected), `error_code` / `error_message` returned by job polling. Investment client: `Summary.is_optimal` / `termination_reason` / `optimality_gap` |
| 1.5.2 | 2026-09-08, 2026-09-11 (server) | Server, 2026-09-08: real solver status in the summary (`Feasible` instead of `Optimal` for time-limit stops) plus `is_optimal`, `termination_reason`, `optimality_gap`. Server, 2026-09-11 release (same version number; earlier 1.5.2 builds lack these): hosted service becomes investment-only (operational keys and `/optimal-bidding` retired) with a first-in-first-out job queue and checkpoint recovery on hard timeouts; `optimization_config.strategy` (`auto` default, `monolithic`, `decomposed`), `abs_gap` (1000 EUR when no tolerance is given), `soc_boundary_policy` (`monthly_fixed` default, `preserve`), no implicit `mip_gap` default; objective bounds, requested/used strategy, fallback reason and elapsed time in the summary; storage `initial_soc_basis`, `soc_anchor_indices`, `soc_anchor_target` default 0.5. Investment client: `mip_gap` accepts any value >= 0 |
| 1.5.1 | 2026-09-02 (client), 2026-09-08 (server) | Server: `optimization_config.mip_gap` accepts any finite value >= 0 (previously 0-0.1). Investment client: import-with-overflow example, `exclusive_with` may target only an `electricity_import` or `cz_distribution_import`, stricter MCP input checks |
| 1.5.0 | 2026-09-02 | Net-metered import/export direction switch: `exclusive_with` on `electricity_export` (the paired import and export never flow in the same interval; a pair whose export price never exceeds its import price adds no solve cost), investment-client sugar device `electricity_import_with_overflow` |
| 1.4.0 | 2026-08-11 | mip_gap applied end to end (default 0.01; previously advertised but silently dropped -- jobs ran at the HiGHS built-in 1e-4), solver timeout cap 900s -> 3600s with configurable INVESTMENT_MAX_TIME_LIMIT and per-job Celery headroom, battery degradation_yearly curve (per-model-year capacity loss via max_soc envelope), capacity_sizing full reservation form (single-tariff restriction lifted), meter label on capacity_reservations results, MCP client-side NPV/IRR in get_job_result |
| 1.3.0 | 2026-08-04 | Capacity reservations (grid capacity tariffs incl. CZ monthly T1/T2), battery power and energy investment sizing, cz_distribution_import device, per-device investment costs, slim InvestmentParameters; removed market unit-cost fields (max_import_unit_cost/max_export_unit_cost); capacity reservations unsupported on gas_import/heat_export; annual_costs_by_year now includes capacity-reservation charges |
| 1.2.9 | - | Profile-based device types, Photovoltaic split into steerable/nonsteerable (investment client; not published, superseded by 1.3.0) |
| 1.2.8 | 2026-02-06 | Remove visualization dashboard, fix CSV metadata row count (investment client patch) |
| 1.2.7 | 2026-02-05 | fetch_url MCP tool, set_timespan intervals param (investment client patch) |
| 1.2.6 | 2026-02-05 | Interactive HTML visualization dashboard (investment client patch, later removed in 1.2.8) |
| 1.2.5 | 2026-02-05 | Windows timezone fix: tzdata runtime dependency (investment client patch) |
| 1.2.4 | 2026-02-04 | get_version MCP tool (investment client patch) |
| 1.2.3 | 2026-02-04 | save_data_file MCP tool, INVESTMENT_DATA_DIR config (investment client patch) |
| 1.2.2 | 2026-02-04 | MCP server for LLM-driven investment planning (investment client patch) |
| 1.2.1 | 2026-02-03 | README Quick Start fixes (investment client + core library patch) |
| 1.2.0 | 2026-02-03 | Multi-environment support, API key lifecycle via PostgreSQL, infrastructure cleanup |
| 1.1.0 | 2026-02-01 | SOC anchoring, HiGHS solver default, version validation, timeout control |
| 1.0.0 | 2025-01-31 | Initial synchronized release |

---

## Related Documentation

- [Server Specification](../server/docs/SERVER_SPEC.md)
- [Investment Client](../client-investment/README.md)
- [Operational Client](../client-operational/README.md)
