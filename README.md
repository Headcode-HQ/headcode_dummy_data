# Headcode Dummy Data Overview

This folder contains synthetic Headcode export data for testing and demos.

## Included Dataset

`headcode_full_export_3y/`

- Simulates a user with 3+ years of activity.
- Includes 227 spot records spanning 2023-01 to 2026-03.
- Includes both:
  - **Canonical FULL backup files** used by Headcode import/export.
  - **Companion CSV files** for easier manual review/editing of reference data.

## Folder Structure

`headcode_full_export_3y/`

- `spots.csv`
- `classes.csv`
- `types.csv`
- `conditions.csv`
- `locations.csv`
- `operators.csv`
- `locomotive_details.csv`
- `reference/classes.json`
- `reference/types.json`
- `reference/conditions.json`
- `reference/locations.json`
- `reference/operators.json`
- `reference/locomotive_details.json`

## Canonical FULL Backup vs Companion CSVs

In Headcode's actual FULL backup flow, the ZIP contains:

- `spots.csv`
- `reference/*.json`
- `photos/...` (not included in this dummy folder)

Reference files are added in:

- `lib/widgets/settings/export_options_section.dart` (keys under `reference/...`)
- `lib/state/spot_log_model.dart` (`exportFullBackupZip` and `importFromZip`)

The top-level reference CSVs in this folder (`classes.csv`, `types.csv`, etc.) are convenience mirrors for users who prefer CSV.

## Schema: `spots.csv`

Source-of-truth header in code:

- `lib/state/spot_log_model.dart` (`_csvHeaderRow`)

Import mapping in code:

- `lib/state/spot_log_model.dart` (`_importFromCsvString`)
- `lib/models/spot.dart` (`Spot` fields)

Columns:

| Column | Type | Maps to in Headcode |
|---|---|---|
| `id` | string | `Spot.id` |
| `locoNumber` | string | `Spot.locoNumber` |
| `locoName` | string | `Spot.locoName` |
| `class` | string | `Spot.className` |
| `locoType` | string | `Spot.locoType` |
| `operator` | string | `Spot.operator` |
| `location` | string | `Spot.location` |
| `startStation` | string | `Spot.startStation` |
| `endStation` | string | `Spot.endStation` |
| `notes` | string | `Spot.notes` |
| `condition` | string | `Spot.condition` |
| `date` | ISO-8601 datetime | `Spot.date` |
| `tenderFirst` | bool string (`true`/`false`/blank) | `Spot.tenderFirst` |
| `onboard` | bool string (`true`/`false`/blank) | `Spot.onboard` |
| `ecs` | bool string (`true`/`false`/blank) | `Spot.ecs` |
| `accompanied` | bool string (`true`/`false`/blank) | `Spot.accompanied` |
| `carriageCount` | integer string/blank | `Spot.carriageCount` |
| `latitude` | decimal string/blank | `Spot.latitude` |
| `longitude` | decimal string/blank | `Spot.longitude` |
| `accuracyMeters` | decimal string/blank | `Spot.accuracyMeters` |
| `locationCapturedAtUtc` | ISO-8601 UTC datetime/blank | `Spot.locationCapturedAtUtc` |
| `photoCount` | integer | Export-only convenience count |
| `photoPaths` | semicolon-delimited paths | `Spot.photoPaths` (mapped when importing ZIP photos) |

Notes:

- In FULL backup exports, `photoPaths` are ZIP-relative paths (for example `photos/...`).
- `photoCount` is not required by importer logic; it is informational.

## Schema: Reference Data Files

These schemas map to model `toMap()` fields and `toJsonString()` outputs:

- `lib/models/locomotive_class.dart` + `lib/state/locomotive_class_model.dart`
- `lib/models/locomotive_type.dart` + `lib/state/locomotive_type_model.dart`
- `lib/models/locomotive_condition.dart` + `lib/state/locomotive_condition_model.dart`
- `lib/models/location.dart` + `lib/state/location_model.dart`
- `lib/models/operator.dart` + `lib/state/operator_model.dart`
- `lib/models/locomotive_details.dart` + `lib/state/locomotive_details_model.dart`

### `classes.csv` and `reference/classes.json`

| Field | Type | Maps to |
|---|---|---|
| `key` | string | `LocomotiveClass.key` |
| `className` | string | `LocomotiveClass.className` |

### `types.csv` and `reference/types.json`

| Field | Type | Maps to |
|---|---|---|
| `key` | string | `LocomotiveType.key` |
| `name` | string | `LocomotiveType.name` |

### `conditions.csv` and `reference/conditions.json`

| Field | Type | Maps to |
|---|---|---|
| `key` | string | `LocomotiveCondition.key` |
| `name` | string | `LocomotiveCondition.name` |

### `locations.csv` and `reference/locations.json`

| Field | Type | Maps to |
|---|---|---|
| `key` | string | `Location.key` |
| `name` | string | `Location.name` |
| `isUserAdded` | bool | `Location.isUserAdded` |

### `operators.csv` and `reference/operators.json`

| Field | Type | Maps to |
|---|---|---|
| `key` | string | `Operator.key` |
| `name` | string | `Operator.name` |
| `isUserAdded` | bool | `Operator.isUserAdded` |

### `locomotive_details.csv` and `reference/locomotive_details.json`

| Field | Type | Maps to |
|---|---|---|
| `key` | string | `LocomotiveDetails.key` |
| `locomotiveName` | string | `LocomotiveDetails.locomotiveName` |
| `recordedNumber` | string | `LocomotiveDetails.recordedNumber` |
| `buildYear` | integer/null | `LocomotiveDetails.buildYear` |
| `builtBy` | string/null | `LocomotiveDetails.builtBy` |
| `powerType` | string/null | `LocomotiveDetails.powerType` |
| `wheelConfiguration` | string/null | `LocomotiveDetails.wheelConfiguration` |
| `designedBy` | string/null | `LocomotiveDetails.designedBy` |
| `length` | decimal/null | `LocomotiveDetails.length` |
| `weight` | decimal/null | `LocomotiveDetails.weight` |
| `pressure` | decimal/null | `LocomotiveDetails.pressure` |
| `wantedAt` | ISO-8601 UTC datetime/null | `LocomotiveDetails.wantedAt` |
| `completedAt` | ISO-8601 UTC datetime/null | `LocomotiveDetails.completedAt` |

## Row Counts (Current Dataset)

- `spots.csv`: 227
- `classes.csv` / `reference/classes.json`: 13
- `types.csv` / `reference/types.json`: 8
- `conditions.csv` / `reference/conditions.json`: 6
- `locations.csv` / `reference/locations.json`: 20
- `operators.csv` / `reference/operators.json`: 20
- `locomotive_details.csv` / `reference/locomotive_details.json`: 143
