# csv

CSV parsing and stringifying for
[NEXA](https://github.com/NEXA-New-Language/nexa): quoted fields,
embedded commas and newlines, `""` quote escapes, and CRLF line
endings. Rows are `[[String]]` — an array of rows, each row an array
of field strings.

Pure NEXA: no FFI, no C, no dependencies. Every action is prefixed
because imported action names share one global namespace in NEXA — the
prefix keeps this package from colliding with your own actions or other
packages.

## Usage

```sh
nexa add csv
```

```nexa
import csv

var rows = csv_parse("a,b\n\"c,d\",\"e\"\"f\"\n")
print(csv_get(rows, 1, 0))        // c,d
print(csv_row(["a", "b,c"]))      // a,"b,c"
print(len(csv_parse("")))         // 0
```

`import csv` pulls in this package's entry file (`src/main.nexa`).
There is no namespacing syntax — after the import you call the prefixed
actions directly, as above.

## API

| Action | Notes |
| --- | --- |
| `csv_parse(text)` | Text → `[[String]]`. Quoted fields may hold commas, CR, LF; `""` is one literal quote |
| `csv_stringify(rows)` | `[[String]]` → text, LF between rows and a trailing LF; zero rows → `""` |
| `csv_escape_field(s)` | One field, quoted only if it contains a comma, quote, LF, or CR |
| `csv_row(fields)` | One row as text, no trailing newline; empty row → `""` |
| `csv_parse_row(line)` | One line → `[String]`; `csv_parse_row("")` is `[""]` (see below) |
| `csv_get(rows, r, c)` | Field at row `r`, column `c`; `""` when out of range |
| `csv_column(rows, index)` | One column as `[String]`, `""` for rows too short |
| `csv_self_check()` | Smoke test, returns `true` |

Parsing rules worth knowing:

- Row separators outside quotes are LF, CRLF, or bare CR. A trailing
  separator does not create an extra row: `csv_parse("a\n")` is one
  row. An empty line in the middle is a row with one empty field:
  `csv_parse("a\n\nb")` has 3 rows and the middle one is `[""]`.
- Empty input is zero rows: `len(csv_parse(""))` is `0`. That is
  deliberately different from `csv_parse_row("")`, which is `[""]` —
  no lines at all versus one empty line.
- A trailing comma means a trailing empty field: `csv_parse("a,")`
  is `[["a", ""]]`.
- Whitespace is never trimmed: `csv_parse(" a , b ")` gives fields
  `" a "` and `" b "`.
- `csv_parse(csv_stringify(rows))` gives `rows` back (the tests check
  this round trip, including Japanese text and fields containing
  commas, quotes, and newlines).

## Failure behavior and honest limits

- **The parser is lenient, not strict.** An unclosed quote reads the
  rest of the input as that field (`csv_parse("\"abc")` is
  `[["abc"]]`). A quote is only special as the very first byte of a
  field — anywhere else it is a literal character
  (`csv_parse("a\"b,c")` gives field `"a\"b"`, and
  `csv_parse(" \"a\"")` gives field `" \"a\""` because the leading
  space came first). Characters after a closing quote are appended
  literally (`csv_parse("\"a\"x,b")` gives field `"ax"`). Nothing is
  rejected; if you need validation, check the shape yourself.
- **A zero-field row cannot round-trip.** It stringifies to an empty
  line, which parses back as `[""]` — CSV cannot tell the two apart.
  Rows with at least one field round-trip exactly.
- **`csv_parse_row` is for one line.** Newlines inside the input are
  not expected; if present, only the first row is returned (a quoted
  field may still span the newline, since parsing is shared with
  `csv_parse`). Use `csv_parse` for multi-line text.
- **Processing is byte-wise.** That is why multi-byte UTF-8 text
  (Japanese, emoji) inside fields is never corrupted: the only
  special bytes are ASCII comma, quote, CR, and LF, which never occur
  inside a UTF-8 sequence. The flip side: invalid UTF-8 bytes pass
  through unchanged too — this package does not validate encoding.
- **No streaming, no delimiter options.** The whole text is parsed in
  memory, the delimiter is always a comma, and fields are built by
  string concatenation, so very large inputs (megabytes in one field)
  will be slow. Fine for config-sized and UI-sized data.

## Development

```sh
nexa check   # type/syntax check of the library itself
nexa test    # assert-based tests in tests/test_csv.nexa
```

Verified against NEXA 1.8.0 (x86_64 Linux, real execution). No dependencies.

## License

MIT — see [LICENSE](LICENSE).
