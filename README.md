# QuoteBerth 1.0

[配布ZIPをダウンロード](./QuoteBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`） · MIT · Offline CSV null/empty-string handoff auditor

An export contains unquoted empty fields for missing values, quoted empty fields for deliberate blanks, and a quoted "NA" stock code. The destination uses a different null token or treats quoting differently. Both imports can succeed without an error while losing the distinction between missing information and an intentionally supplied string.

QuoteBerth compares the **actual PyArrow string-column import** under two explicitly supplied null policies. It retains lexical byte ranges, displays every changed meaning and tests whether the desired string/null value can be represented under the target policy. It builds a separate CSV only when all changes are representable and a real destination parse exactly matches the source import. Only changed field spans are rewritten; the rest of the original file, including header, BOM, delimiters, line endings and unaffected quoting, remains byte-identical.

## Run

Python 3.10+ with PyArrow 25.0.1 (free official dependency in requirements.txt); tests additionally use pandas 2.2.3. No account, server, network or upload at runtime. This ZIP does not contain or install dependencies. Use your trusted existing environment or install requirements from the official package registry yourself.

1. Open the synthetic example audit JSON or run:

       python quote_berth.py audit examples/handoff.csv examples/bridge.json

2. Review both source and target policies and the audit. Only use the decoded source semantics when the source policy is known to be correct. The report has input_sha256, profile_sha256, source/target null and empty-string counts, every changed field's data-record ordinal and column ordinal (both 1-based), header, original lexeme and quoted status, half-open original byte range (0-based), source/target values, proposed lexeme and reason. Null in JSON means null, while "" means a zero-length string. The raw lexeme and values may be sensitive: keep report and CSV local.

3. With the exact hashes printed by your audit, replace INPUT_HASH and PROFILE_HASH below:

       python quote_berth.py export examples/handoff.csv examples/bridge.json --expect-input-sha256 INPUT_HASH --expect-profile-sha256 PROFILE_HASH --output reviewed.csv

   A new output path is required. The audit is recomputed against both hashes and native readers before any write. The target imports the CSV using **the exact target options**, not spreadsheet inference. The program reopens the resulting file to check the written bytes. Export prints the same audit JSON. Exit 0: audit successful, or export verified; 2: export withheld because some meanings are unrepresentable or output exceeds size bound; 1: malformed, unsupported, changed hashes, native disagreement, or I/O error. Audit can return 0 with status blocked: read the status.

## Profiles and decision rule

Each profile has three options identical to the named PyArrow ConvertOptions:

- null_values: explicitly ordered array of 0–64 distinct bare UTF-8 tokens, each at most 100 bytes. Empty string is permitted; comma, quotes, CR, LF, NUL and BOM are not.
- strings_can_be_null: Boolean.
- quoted_strings_can_be_null: Boolean.

See examples/bridge.json. Every column is explicitly string, with no type inference. If string nulls are enabled, an unquoted marker maps to null. A quoted marker maps to null only when the quote switch is enabled. Otherwise the value is its exact decoded string. Matching is exact, with no trimming, case folding or Unicode normalization.

For a field whose target value differs from its source value:

- A desired null is representable only if target string nulls are enabled and at least one token exists. Emit the first configured target marker, unquoted.
- A desired literal that the target sees as null is representable only if the target protects quoted markers. Emit its quoted, double-quote-escaped literal.
- If neither route works, retain its witness in the report and withhold the entire output.
- Do not change fields that are already equivalent. A no-change export is byte-identical.

The rule is complete for the supported token/quote grammar, **conditional on native agreement**. Native verification is a separate necessary guard: it compares every source, target-before and target-after cell with the lexical model. A model disagreement stops the operation; it is not silently corrected or extrapolated to other reader versions.

## Examples

The seven synthetic records have 21 data cells, mixed CRLF/LF, a UTF-8 BOM, quoted multiline text, doubled quotes and Japanese text. The source policy counts four nulls and one empty string. The unmodified target in bridge.json reads three nulls and three empty strings; three meanings change. bridge-expected.csv is the exact verified result.

- bridge: three representable changes; old bare null becomes NULL, bare literal NULL gains quotes.
- collapse: six changed meanings, four impossible literal-marker distinctions. No output.
- no-null: four source nulls cannot be represented. No output.
- unchanged: zero edits, identical bytes.

## Scope and limitations

- Comma delimiter, doubled-quote escaping, UTF-8 (optional initial BOM), LF/CRLF record separators, at least two distinct nonempty single-line header names and a rectangular table. Quoted fields may contain multiline text. No NUL, ragged rows, blank physical records, unescaped quotes, bare CR record separators, alternate delimiters, compression, BOM elsewhere in headers or type inference. At most 1 MiB input/output and 20,000 cells including header; configuration at most 32 KiB.
- Header-only supported with a terminating line break (actual reader may reject an unterminated header). Unterminated final data record is supported only when native verification agrees.
- A concrete PyArrow 25.0.1 discrepancy: the final unquoted empty field after a quoted field at end of file, for example id,value followed by a newline then "A", with no terminal newline, can be read as empty string even when the documented quote-sensitive policy would imply null. The tool refuses this input and also refuses a proposed edit that would create the discrepancy. See guards.py. It does not silently normalize line endings.
- All columns are text/null. This is not a numeric/date schema converter, formula sanitizer, Excel detector, SQL importer, streaming parser, concurrent-file lock, atomic multi-file transaction, or guarantee of external import parity. Use a closed copy. A failed I/O write can leave a partial new file: inspect before retrying. Spreadsheet formula-like data is preserved; do not open untrusted CSVs as formulas.
- Tested on Linux Python 3.12.16, PyArrow 25.0.1, pandas 2.2.3. Other OS, Arrow release and real business data untested. No PostgreSQL server, pandas destination repair or Excel import validation is claimed.

## Difference from existing tools / primary sources

- [Arrow 25.0.1 ConvertOptions](https://arrow.apache.org/docs/25.0/python/generated/pyarrow.csv.ConvertOptions.html) provides configurable string null interpretation and quote-sensitive recognition. QuoteBerth uses those real options; its additional step is old/target comparative witnessing, field-span preservation, explicit representability guards and end-to-end output verification.
- [PostgreSQL 17 COPY](https://www.postgresql.org/docs/17/sql-copy.html) documents the similar unquoted empty null / quoted empty literal distinction and per-column overrides. QuoteBerth addresses the related handoff risk in Arrow only, not COPY syntax or its optional FORCE policies.
- [pandas read_csv](https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html) documents na_values, keep_default_na and na_filter. The included pandas C parser demonstration shows both quoted and unquoted marker fields collapsing to missing under an explicit marker list; no general equivalence between pandas and Arrow is asserted.

Existing local works LineReceipt maps physical/error record numbering, CommaBalance resolves numeric separator interpretations, NullFence compares SQL composite exclusion null semantics, and SchemaQuay distinguishes Parquet absent fields from stored nulls. QuoteBerth covers per-field CSV lexical quoting and target representability instead. The GitHub repository search of Masanori-Spec for CSV/null/quoted produced no matches; this is a limited observed search, not a novelty/patent or demand claim.

## Verification

From the extracted directory, the synthetic fixture generator expects new output names. To replay without replacing originals, copy the source and tests to a fresh directory first or move the existing example outputs aside.

    python tests/fixtures.py
    python tests/oracle.py
    python tests/guards.py

See verification/oracle.json and verification/guards.json. The oracle generates known lexical field values with Python csv.writer, independent null truth-table and exhaustive permitted text/quote representations; compares with Python csv.reader and a separately configured actual PyArrow consumer; checks every app witness and exact byte reconstruction of emitted files; and exercises the real pandas C parser with explicit null options. The guards include true native-parser discrepancies and controls.
