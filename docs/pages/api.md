# API reference

Use the `httpheaders` namespace. Parsers and formatters can fail with `httpheaders.Error`. Propagate failures with `?` or inspect them with `try`.

## Media types

`parse_content_type(value: str)` returns `ContentType`. It accepts a concrete media type, lowercases the type and subtype, and rejects wildcard components. Parameters require `name=value` without whitespace around the equals sign. The parser skips empty parameter slots. Repeating a name, even with different casing, fails with `DuplicateParameter`. A missing name returns `.None` from `param`.

| Member                   | Result                                                                                                           |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| `media_type: str`        | Normalized type and subtype, such as `text/plain`.                                                               |
| `params: Vec<Parameter>` | Parameters in source order. Each `Parameter` holds a lowercase `name` and an unquoted `value`. Both are strings. |
| `param(name: str)`       | A case-insensitive lookup returning `Option<str>`.                                                               |
| `format()?`              | A validated `str` with quoting and escaping applied.                                                             |

## Content disposition

`parse_content_disposition(value: str)` returns `ContentDisposition` with a lowercase `kind: str` and `params: Vec<Parameter>`. It supports the same `param` and `format` methods as `ContentType`. Every semicolon must introduce a parameter. Duplicate names fail case-insensitively. Spaces around the equals sign are accepted.

- `filename()?` returns `Option<str>`. It decodes a UTF-8 `filename*` first, then uses `filename` if the extended parameter is absent. It rejects invalid escapes, unsupported charsets, and control characters. It can return a path supplied by the peer.
- `param("filename*")` preserves the charset, optional language component, and encoded bytes. The language check covers subtag shape only.
- `attachment(filename: str)?` returns a complete `str` field value. It quotes ASCII names and uses [RFC 8187](https://www.rfc-editor.org/rfc/rfc8187) for Unicode names. Empty names, `.`, `..`, path separators, colons, and control characters fail.

## Links

| Call                                      | Result                                                                                                            |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `parse_links(values: [str])?`             | `Vec<Link>` in wire order across all supplied lines.                                                              |
| `link_for(values: [str], relation: str)?` | `.Some(target)` for one unanchored match, `.None` for zero, or `InvalidLink` for more.                            |
| `next_link(values: [str])?`               | The same lookup for `next`.                                                                                       |
| `link.has_rel(relation: str)`             | A `bool` for a whole relation name, compared without ASCII case sensitivity. This method includes anchored links. |

Each `Link` has a `target: str`, `relations: Vec<str>`, `anchor: Option<str>`, and `params: Vec<LinkParam>`. Parameters include `rel` and `anchor`. A `LinkParam` has a lowercase name and an optional string value. Extended parameter values stay encoded.

This strict [RFC 8288](https://www.rfc-editor.org/rfc/rfc8288) parser requires one `rel` per link, at most one `anchor`, and well-formed quoted strings. It checks URI characters and percent escapes. It leaves URL resolution, scheme validation, and origin policy to the caller.

## Content ranges

`parse_content_range(value: str)?` returns a `ContentRange`. Use `range.format()?` to write a validated value. Only the `bytes` unit is supported.

| Variant                       | Meaning                                                                                                                     |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `.Bytes(first, last, length)` | Inclusive `u64` endpoints and an `Option<u64>` total. The last offset must be at least the first and below any known total. |
| `.Unsatisfied(length)`        | An unsatisfied range with a known `u64` total, such as `bytes */10`.                                                        |

## Dates and retries

| Call                              | Result                                                                          |
| --------------------------------- | ------------------------------------------------------------------------------- |
| `parse_http_date(value: str)?`    | Signed Unix seconds as `i64`.                                                   |
| `format_http_date(seconds: i64)?` | A canonical GMT date string.                                                    |
| `parse_retry_after(value: str)?`  | `RetryAfter.Delay(u64)` for whole seconds or `RetryAfter.Date(i64)` for a date. |
| `retry.format()?`                 | A `str` in the selected form.                                                   |
| `retry.delay(now_seconds: i64)`   | Remaining seconds as `u64`, floored at zero. No clock access.                   |

Dates use the [IMF-fixdate](https://www.rfc-editor.org/rfc/rfc9110#section-5.6.7) form, such as `Sun, 06 Nov 1994 08:49:37 GMT`. The parser checks the weekday and supports years 0000 through 9999. Obsolete date forms and leap seconds are outside this parser’s scope.

## Cache control

`parse_cache_control(value: str)?` returns `CacheControl`. The `directives: Vec<Directive>` collection preserves source order. Each directive has a lowercase `name: str` and a `value: Option<str>`. Unknown extensions survive parsing.

| Method             | Result                                                                                    |
| ------------------ | ----------------------------------------------------------------------------------------- |
| `has(name: str)`   | Whether the directive occurs, including flags.                                            |
| `value(name: str)` | The unquoted argument as `Option<str>`. Flags and missing directives both return `.None`. |
| `max_age()?`       | The optional `u64` lifetime in seconds.                                                   |
| `format()?`        | A validated `str` with field name lists quoted.                                           |

The parser rejects duplicate directive names, missing required lifetimes, overflowing seconds, and arguments on recognized flags such as `no-store`. It validates common directive syntax without deciding whether a response can be cached.

Use `parse_cache_control_lines(lines: [str])?` for repeated fields. Empty list members are ignored. A quoted argument must close within its own line. Duplicate directives across lines and inputs containing no directives fail.

- `delta_seconds(name)?` reads an optional `u64` for max-age, s-maxage, min-fresh, stale-while-revalidate or stale-if-error. Other names fail.
- `max_stale()?` returns `MaxStale.Absent`, `.Unlimited` for a bare flag or `.Seconds(n)` for an explicit limit, including zero.
- `applies_to(directive, field)?` checks whether private or no-cache covers a field. A bare directive covers every field. A qualified list matches whole names without regard to ASCII case.

## Languages and Vary

`parse_accept_language(value: str)?` returns `Vec<Language>` in source order with duplicates and exclusions intact. A `Language` holds a lowercase basic `range: str` or `*` and a `quality: u64` from 0 through 1,000. The default is 1,000. `format_accept_language(languages: [Language])?` returns a string with exact decimal weights and omits the default weight.

`parse_vary(value: str)?` returns `Vec<str>` with lowercase, unique names in first-seen order. `format_vary(names: [str])?` validates, deduplicates, and joins the names. Both reject mixing `*` with a named field. Both list parsers skip empty members.

Use `parse_accept_language_lines(lines)?` or `parse_vary_lines(lines)?` with a slice of field values in wire order. Language ranges retain duplicates. Vary names deduplicate across all lines.

`merge_vary(lines, fields)?` appends field names to existing Vary lines and returns a formatted string. A standalone wildcard on either side covers all fields. Each side must be valid independently. A mixture such as `["*", "Origin"]` on one side fails.

## Limits

- For these three repeated-field parsers the combined value, including one comma between lines, must fit in `MAX_FIELD_BYTES`. An empty line still costs a separator when adjacent to another line.

- `MAX_FIELD_BYTES` is 16,384. The limit applies to each input and each formatted output independently. Quoting or adding spaces can make an output larger.
- Fields reject ASCII controls except horizontal tab, and reject DEL. Individual grammars can further restrict tabs.
- Link parsing allows 256 lines, 65,536 total bytes, and 256 links. All failures during Link parsing map to `InvalidLink`.
- Supply field values as UTF-8 strings. Check the number of field lines before decoding a single-valued field. Pass all `Link` lines to one lookup so it can detect ambiguous matches.

## Errors

`httpheaders.Error` omits the original field value. Log the error variant and field name if the value could contain private data.

| `httpheaders.Error`                                | Check                                                                     |
| -------------------------------------------------- | ------------------------------------------------------------------------- |
| `FieldTooLong`, `InvalidControl`                   | Encoded byte count and control characters.                                |
| `InvalidToken`, `InvalidQuotedString`              | Delimiters, escapes, and closing quotes.                                  |
| `InvalidParameter`, `DuplicateParameter`           | Parameter separators, assignments, and repeated names.                    |
| `InvalidMediaType`, `InvalidFilename`              | Concrete type and subtype, filename charset, escapes, and basename rules. |
| `InvalidLanguage`, `InvalidQuality`, `InvalidVary` | Range syntax, decimal weights, and wildcard use.                          |
| `InvalidRange`, `InvalidDate`, `InvalidDelay`      | Endpoints, calendar validity, and numeric bounds.                         |
| `InvalidCacheControl`                              | Directive names, argument requirements, and duplicate entries.            |
| `InvalidLink`                                      | Field limits, relation syntax, quoted values, and ambiguous matches.      |

See the [field guide](guide.md) for runnable examples.
