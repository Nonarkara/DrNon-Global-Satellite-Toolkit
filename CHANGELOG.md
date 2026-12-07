# Changelog

All notable changes to the DrNon Global Satellite Toolkit are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed
- Examples (`examples/*/registry.ts`) now import the correct module paths after the file renames between v2.0 and v2.1 (`./thailand/pksb` not `pksb-transit`, `./conflict-events/predicthq` not `./news-info/predicthq`).
- Example module names normalized to actual exports: `openSkyNetwork` (was `openskyNetwork`), `predicthq` (was `predictHq`), `flightlabsThai` (was `flightLabsThai`).
- README no longer carries a duplicate banner reference (the working banner is `docs/hero-banner.png`).

### Removed
- Dropped the 3 example `page.tsx` files — they referenced components that don't exist. The default `src/app/page.tsx` is the right page for all module sets; the examples now only swap `registry.ts`.
- Dropped the orphaned `assets/banner.jpg` (1.3 MB JPG) in favor of the lighter, newer `docs/hero-banner.png` (3.7 MB PNG).

## [2.2.0] — 2026-10-05

### Added
- **STAC imagery pipeline** — search Sentinel-2 / Landsat / Sentinel-1 across NASA CMR, AWS Earth Search, Planetary Computer, Element 84, CDSE. New `/api/stac/search` route handler and `STAC_IMAGERY` module.
- **GISTDA integration** — `gistda-gateway` and `gistda-gflood` modules reading the GISTDA Open API catalog and Disaster Platform flood-tile service.
- **Spectral indices** — NDVI / NDWI / NBR band-math utility (`src/lib/spectral-indices.ts`) for any raster you can fetch via STAC.
- **Overpass prediction** — TLE-based satellite pass prediction (`src/lib/overpass.ts`) using `satellite.js`.
- **MCP server** — `mcp/server.mjs` exposes the registry + spectral-index helpers as Model-Context-Protocol tools for AI agents.
- **Vitest** — `npm test` runs the new test suite under `tests/`.
- **Docker** — `Dockerfile` + `docker-compose.yml` for one-command containerised runs; `make docker` for the app and `make docker-tiler` for a local TiTiler.
- **Module count 30 → 38** with verified, honest tier labels (live / mock / authenticated / paid).
- **Docs**: `docs/FREE-EO-SOURCES.md`, `docs/capabilities.md`, `docs/data-sources.md` enumerate every source and what the toolkit actually does with it.
- **ESLint flat config** (`eslint.config.mjs`) — replaces the deprecated `next lint` defaults.

### Changed
- README is now a 42 KB civic + technical document. Run-it-in-30-seconds quick-start is the new top-of-page experience.
- Module naming aligned to file paths: `pksb` not `pksb-transit`; the import surface and the directory tree match.

## [2.1.0] — 2026-09-06

### Added
- **Banner, OSS scaffolding, docs, and 3 worked examples** — initial public release of the curated template.
  - `assets/banner.jpg` (later replaced by `docs/hero-banner.png`).
  - `.github/workflows/ci.yml` — lint + build + Python smoke test.
  - `.github/ISSUE_TEMPLATE/` (bug, feature, new-module) + `PULL_REQUEST_TEMPLATE.md`.
  - `AGENTS.md` (cross-agent spec for Codex / Cursor / Aider / Gemini CLI) — companion to the existing `CLAUDE.md`.
  - `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` (Contributor Covenant 2.1), `SECURITY.md`.
  - `docs/architecture.md` (system overview + module contract) and `docs/authoring-a-module.md` (step-by-step tutorial).
  - `examples/city-monitor/`, `examples/disaster-watch/`, `examples/southeast-asia/` — 15 / 12 / 30 curated module sets respectively, plus 15 AOI constants for the regional deployment.

## [2.0.0] — 2026-08-19

### Changed
- **Transformed into a runnable Next.js dashboard template** — extracted from a production geopolitical monitoring system into a cloneable framework. Renamed the package to `drnon-global-satellite-toolkit`. New `src/` layout with `app/`, `api/`, `modules/`, `engine/`, `overlays/`, `basemaps/`, `grid/`, `storage/`, `registry/`, `providers/`, `types/`. 30 pluggable data-source modules across 6 categories. Zero-config mock data on every module.

## Earlier history

Versions 1.x were internal production deployments in Dr Non's smart-city practice and were never publicly tagged. The intellectual content (module contract, overlay engine, storage tier abstraction, registry of 80+ satellite APIs across the same number of space agencies) was developed iteratively from 2024 onward and first appeared publicly at v2.0.0.

[Unreleased]: https://github.com/Nonarkara/DrNon-Global-Satellite-Toolkit/compare/v2.2.0...HEAD
[2.2.0]: https://github.com/Nonarkara/DrNon-Global-Satellite-Toolkit/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/Nonarkara/DrNon-Global-Satellite-Toolkit/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/Nonarkara/DrNon-Global-Satellite-Toolkit/releases/tag/v2.0.0
