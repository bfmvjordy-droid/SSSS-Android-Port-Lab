# cpk module

Read-only, range-based CPK binary reader with header/TOC validation and
inventory contrast (`ByteSource` + `CpkHeaderReader` + `CpkTocReader` +
`CpkInventoryProjector` + `CpkBinaryComparator` + `CpkValidationService`).
The CPK is never loaded in full; only the header prefix, the header UTF table
and the bounded TOC range are read under a read budget. Content ranges are
never read in normal mode, and `--sample` is bounded by the same budget.

Modules:

- `ByteSource` (`FileByteSource`, `MemoryByteSource`): read-only byte source
  with `size()` and `read_at(offset, size)`. `FileByteSource` performs seeked
  range reads with 64-bit `streamoff` validation; `MemoryByteSource` serves
  synthetic fixtures.
- `ReadBudget`: read-size accounting used by every header/TOC/sample read.
- `UtfTable`/`UtfTableReader`: reusable big-endian UTF table parser for the
  header table and the TOC table, validating offsets, sizes, flags, types,
  storage modes and string/data areas.
- `CpkHeaderReader`: reads the `CPK ` signature prefix and the header UTF
  table; emits `BIN-001`/`BIN-002` on failure.
- `CpkTocReader`: reads the `TOC `/`@UTF` wrapper and `CpkTocInfo` rows;
  emits `BIN-003`.
- `CpkInventoryProjector`: derives `InventoryRow` entries from raw TOC rows,
  preserving original fields (`ID`, `UserString`, extra columns) and deriving
  `add_offset` via `AddOffsetCalculator::calculate(toc_offset,
  content_offset)`; emits `BIN-004`.
- `CpkBinaryComparator`: order-independent TOC-CSV contrast; emits `BIN-005`.
- `CpkValidationService`: orchestrates validation and emits `BIN-001..007`
  (including `BIN-006` optional sampling and `BIN-007` JSON metadata contrast).

Rules implemented: `BIN-001..007` (see `docs/RULES.md` for the full rule
matrix).

CLI: `validate-cpk --cpk <archivo> --summary <json> [--csv
<inventario.csv>] [--header-only] [--sample N] [--format text|json]
[--output <archivo>]`. `--header-only` omits TOC/CSV; without
`--header-only`, `--csv` is required. Exit codes: `0` valid, `1` validation
errors, `2` usage/IO/parse, `3` internal failure.

Contrast with real CPKs is `[NO VERIFICADO]`: no real CPK binary was read in
this phase, so layout values against real bytes remain unverified.
