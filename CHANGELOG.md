# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- **Multi-postal-code support (`sub_district_postal_codes`)**:
  - Added `csv/sub_district_postal_codes.csv`, `json/sub_district_postal_codes.json`, and the `sub_district_postal_codes` table in `sql/mariadb_thailand-geodata.sql` (7,525 rows covering all 7,436 sub-districts).
  - Covers all **86 sub-districts** across Thailand with more than one postal code (including 3 sub-districts with 3 postal codes), with `IS_PRIMARY`, `DETAIL_THAI`, and `DETAIL_ENGLISH` area/moo/soi notes.
  - Updated `er-diagram/thailand-geodata.erd` with the `sub_district_postal_codes` entity and foreign key relationship to `sub_districts`.
- **Data Sources documentation**: Added official Thailand Post reference (*Nationwide Postal Codes by Locality*, May 2018) and audit dataset attribution to `README.md` and `README_EN.md`.

### Changed
- **Primary postal codes aligned with Thailand Post**: Updated `POSTAL_CODE` for 13 sub-districts in `csv/sub_districts.csv`, `json/sub_districts.json`, and `sql/mariadb_thailand-geodata.sql` so every `sub_districts.POSTAL_CODE` matches the `IS_PRIMARY = 1` record in `sub_district_postal_codes`:
  - `160608` บางพึ่ง (`15110` → `15180`), `210109` เนินพระ (`21000` → `21150`), `400701` น้ำพอง (`40140` → `40310`), `500606` สบเปิง (`50150` → `50330`), `520904` พระบาทวังตวง (`52230` → `52180`), `530302` หาดล้า (`53190` → `53150`), `710604` ท่าล้อ (`71000` → `71110`), `720712` ทุ่งคอก (`72110` → `72190`), `730206` สระสี่มุม (`73180` → `73140`), `800122` ท่าเรือ (`80000` → `80290`), `810116` อ่าวนาง (`81000` → `81180`), `900904` ควนรู (`90180` → `90220`), `940404` ดอน (`94190` → `94130`).
- **Web demos updated for multiple postal codes**:
  - `examples/postal-lookup/index.html`: Lazy-loads `sub_district_postal_codes.json` and displays all applicable postal codes with a **Primary / หลัก** badge, Thai/English area details, and individual Copy buttons.
  - `examples/web-app/app.js`: Searches across all postal codes (including secondary/exception codes) and displays multiple postal codes separated by ` / ` with hover tooltips.
  - `examples/web-map/app.js`: Aggregates all unique postal codes (including exception codes) per province in the info panel.

## [2026-06-15]

### Added
- `examples/postal-lookup/`: Standalone postal code lookup demo with cascading searchable comboboxes, clear buttons, and one-click clipboard copy.

### Fixed
- Fixed stuck loader in `postal-lookup` by lazy-loading `sub_districts.json`.
- Fixed `[hidden]` attribute being overridden by `display: flex` specificity in `postal-lookup`.

## [2026-04-29]

### Added
- `examples/web-map/`: Interactive Thailand choropleth map demo built with Leaflet showing district counts and province postal codes.
- `examples/web-app/`: Added postal code lookup by sub-district name (Thai/English) or 5-digit postal code.

## [2025-09-14]

### Added
- Multi-language usage examples in `examples/` (Python, JavaScript/Node.js, Java, Go, PHP, C#) and the interactive `web-app` demo with hierarchical province → district → sub-district navigation.

## [2024-10-27]

### Added
- Initial release of Thailand Geodata dataset (77 provinces, 928 districts, 7,436 sub-districts) in CSV, JSON, and MariaDB SQL formats with ER diagram.
