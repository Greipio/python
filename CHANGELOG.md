# Changelog

## 2.0.1 — 2026-12-31

### Changed

- Aligned package metadata versions (`pyproject.toml`, `setup.py`, `greip.__version__`).
- Dependency and Dependabot configuration updates.

## 2.0.0 — 2026-03-19

### Breaking

- **Greip API v2** (`https://v2.greipapi.com`) with Bearer authentication.
- Parses `success` / `data` envelope; raises on `success: false`.
- Routes and HTTP methods updated (e.g. `score/ip`, `lookup/countries`, POST profanity and payments).
- Response objects expose v2 field names (`is_valid`, nested `ip`, ASN `number`, `risk_level`).

### Added

- `scripts/live_integration.py` for live smoke tests (set `GREIP_TOKEN`).
