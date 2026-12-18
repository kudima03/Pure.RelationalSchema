# Changelog

All notable changes to Pure.RelationalSchema are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [3.0.0] — 2026-12-18

### Changed

- **Breaking:** `Equals` now throws `NotSupportedException` on every type, as
  `GetHashCode` and `ToString` already did. Previously, two instances built
  from equal values could silently compare as different. This also affects
  `==` and `!=` between two different instances of the same concrete type,
  `x == null` on a non-null variable of a concrete type (use `x is null`
  instead), and APIs that call `Equals` internally, such as
  `List<T>.Contains`. Compare the underlying values instead, e.g.
  `a.Name.TextValue == b.Name.TextValue`.
- **Breaking:** Updated the `Pure.Primitives` dependency from 3.8.0 to 4.1.0.
  The `Name` of every column type now also throws from `Equals`, so compare
  its `TextValue` instead.

## [2.2.0] — 2026-11-11

### Added

- Added `net11.0` as a target framework.

### Changed

- Updated `Pure.Primitives` dependency from 3.7.0 to 3.8.0.
- Updated `Pure.RelationalSchema.Abstractions` dependency from 1.2.0 to 1.3.0.
- CI and the dev container now use the .NET 11 SDK.

## [2.1.0] — 2026-10-22

### Changed

- Updated `Pure.Primitives` dependency from 3.6.5 to 3.7.0.
- The NuGet package now includes `README.md`.
- Assembly version is now derived from the release tag.
- Releases are published to NuGet via trusted publishing.

## [2.0.3] — 2026-06-25

- Maintenance release: dependency and build updates.

## [2.0.2] — 2026-05-20

- Maintenance release: dependency and build updates.

## [2.0.1] — 2026-05-07

- Maintenance release: dependency and build updates.

## [2.0.0] — 2026-03-11

### Removed

- **Breaking:** `RowDeterminedHashColumn` removed from the `Column` namespace.

## [1.4.0] — 2026-03-02

### Added

- **`DoubleColumnType`** — `IColumnType` implementation with `Name` `"double"`.
- **`FloatColumnType`** — `IColumnType` implementation with `Name` `"float"`.
- **`UuidColumnType`** — `IColumnType` implementation with `Name` `"uuid"`.

## [1.3.0] — 2025-12-02

### Changed

- Package now multi-targets `net7.0`, `net8.0`, `net9.0`, and `net10.0` (previously `net9.0` only).

## [1.2.0] — 2025-11-04

- Maintenance release: dependency and build updates.

## [1.1.0] — 2025-09-28

### Added

- **`RowDeterminedHashColumn`** — `IColumn` implementation with `Name` `"determined_hash_column"` and `Type` `DeterminedHashColumnType`.

## [1.0.0] — 2025-09-26

### Added

- **`DeterminedHashColumnType`** — `IColumnType` implementation with `Name` `"determined_hash"`.

### Changed

- **Breaking:** `ForeignKey.ReferencingColumn` and `ForeignKey.ReferencedColumn` (single `IColumn`) replaced by
  `ReferencingColumns` and `ReferencedColumns` (`IEnumerable<IColumn>`), allowing composite foreign keys over
  multiple columns.

## [0.3.0] — 2025-09-22

### Added

- **`BoolColumnType`** — `IColumnType` implementation with `Name` `"bool"`.

## [0.2.0] — 2025-08-21

### Added

- `IColumnType.Name` is now a public property (`DateColumnType`, `DateTimeColumnType`, `IntColumnType`,
  `LongColumnType`, `StringColumnType`, `TimeColumnType`, `UIntColumnType`, `ULongColumnType`,
  `UShortColumnType`), previously accessible only through an explicit interface implementation.

## [0.1.0] — 2025-06-24

### Added

Initial release of `Pure.RelationalSchema` — sealed record implementations of the relational schema
domain model from `Pure.RelationalSchema.Abstractions`:

- **`Schema`** — a named schema containing tables and cross-table foreign keys (`ISchema`).
- **`Table`** — a named table with columns and indexes (`ITable`).
- **`Column`** — a named column with an associated column type (`IColumn`).
- **`Index`** — a unique or non-unique index over one or more columns (`IIndex`).
- **`ForeignKey`** — a referential constraint between columns in two tables (`IForeignKey`).
- Column types (`IColumnType`): `StringColumnType`, `IntColumnType`, `LongColumnType`, `UIntColumnType`,
  `ULongColumnType`, `UShortColumnType`, `DateColumnType`, `TimeColumnType`, `DateTimeColumnType`.
