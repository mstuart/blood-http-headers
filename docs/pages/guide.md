# Field guide

Pass the value after the colon to a parser. Use the returned type to read individual fields or write a normalized value.

## Read a response

For a single-valued field such as `Content-Type`, check how many values the response contains. Handle a missing field according to the endpoint contract. Reject duplicates before relying on a value.

This test runs against Blood’s HTTP client stub. It uses raw entries so invalid UTF-8 reaches the error path. In [Blood 0.0.27](https://github.com/anomalyco/blood/blob/v0.0.27/pkg/http/client/headers.blood), `get_all` skips values it cannot decode.

```blood
namespace examples

test "inspect the media type on an HTTP response" {
    provide { http.Client.Stub(http.ClientStubConfig.empty()) } {
        let fields = http.ClientHeaders.new()
        fields.set("Content-Type", "application/json; charset=utf-8")?
        http.ClientStubCtrl.add_route(http.StubRoute.ok(
            .Get, .Target { target: "/books" }, 200u16,
            move fields, std.bytes.of_str("[]"),
        ))

        let response = http.Client.get("https://api.test/books")?.filter_status_ok()?
        let types: Vec<str> = []
        for field in response.headers.entries() {
            if std.text.eq_ignore_ascii_case(field.name, "content-type") {
                types.push(std.text.from_utf8_slice(field.value.view_of())?)
            }
        }
        assert types.len() == 1u64
        let media = httpheaders.parse_content_type(types[0])?
        assert media.media_type == "application/json"
        assert media.param("charset") == .Some("utf-8")
    }
}
```

Run `bash scripts/check-examples.sh` from the package root to try this example. Only the example application needs the official `http` package. Its [TLS implementation](https://github.com/anomalyco/blood/blob/v0.0.27/pkg/http/package.blood) is pre-alpha. Use a transport you trust for production traffic.

## Read media parameters

Splitting a field on semicolons can truncate a quoted value. Use `param` to read a value by name. Compare the normalized media type before selecting a decoder.

```blood
namespace examples

test "read quoted parameters" {
    let field = "Text/Plain; Charset=UTF-8; title=\"notes; draft\""
    let media = httpheaders.parse_content_type(field)?
    assert media.media_type == "text/plain"
    assert media.param("charset") == .Some("UTF-8")
    assert media.param("title") == .Some("notes; draft")
}
```

A field with no `charset` parameter is valid. Decide whether your endpoint permits an unspecified charset. If the sender includes the parameter twice, reject the ambiguous field before decoding the body.

```blood
namespace examples

test "distinguish an absent charset from conflicting declarations" {
    let media = httpheaders.parse_content_type("text/plain")?
    assert media.param("charset") == .None
    let field = "text/plain; charset=utf-8; Charset=us-ascii"
    assert (try httpheaders.parse_content_type(field)) is .Err(.DuplicateParameter)
}
```

When writing a response, `media.format()?` quotes and escapes parameter values as needed. It can change casing, whitespace, and quoting. Keep the original bytes for any signature check.

## Send a download name

Use `attachment` to construct a response header from a basename. For a Unicode name, it emits a UTF-8 `filename*` parameter with percent encoding.

```blood
namespace examples

test "round-trip a Unicode filename" {
    let value = httpheaders.attachment("café.txt")?
    let parsed = httpheaders.parse_content_disposition(value)?
    assert parsed.kind == "attachment"
    assert parsed.filename()? == .Some("café.txt")
}
```

When both `filename` and `filename*` occur, `filename()` prefers `filename*`. A malformed extended value fails parsing even if a plain fallback exists. Treat incoming names as display metadata. Generate a storage key locally and enforce your own extension and filesystem rules.

## Follow repeated links

Pass all `Link` lines in one call. The library recognizes commas inside angle brackets and quotes, and it matches a relation in a list of space-separated names.

```blood
namespace examples

test "read two Link field lines" {
    let fields: Vec<str> = [
        "</books>; rel=first",
        "<?page=2>; rel=\"next last\"; title=\"Books, continued\"",
    ]
    assert httpheaders.next_link(fields.view_of())? == .Some("?page=2")
    assert httpheaders.link_for(fields.view_of(), "first")? == .Some("/books")
}
```

`next_link` returns `.None` when no unanchored link matches. If two match, the lookup fails with `.InvalidLink`. Stop pagination on either outcome and report malformed input separately. The returned target can be relative. Resolve it against the response URL, validate the resulting origin, and check redirect policy before attaching credentials.

## Respect retry delays

A server can supply a delay in seconds or an absolute HTTP date. Pass the current Unix time in seconds to `delay`. Only retry an operation you know is safe to repeat. Expired dates return zero. Cap the result against your retry budget before converting to milliseconds.

```blood
namespace examples

test "compute a delay with an explicit clock" {
    let retry = httpheaders.parse_retry_after("Sun, 06 Nov 1994 08:49:37 GMT")?
    let now = httpheaders.parse_http_date("Sun, 06 Nov 1994 08:49:07 GMT")?
    assert retry.delay(now) == 30u64
}
```

## Check download ranges

Byte offsets include the last position. A response carrying `bytes 5-9/10` covers five bytes. For a resumed download, also verify the response status, expected starting position, body length, and resource validator.

```blood
namespace examples

test "validate inclusive byte positions" {
    let field = httpheaders.parse_content_range("bytes 5-9/10")?
    assert field == .Bytes(5, 9, .Some(10u64))
    assert field.format()? == "bytes 5-9/10"
    assert (try httpheaders.parse_content_range("bytes 5-10/10")) is .Err(.InvalidRange)
}
```

## Read cache directives

Use `has` to detect a flag, even when it has no argument. `max_age` returns the advertised lifetime. Computing freshness also requires the response age and the other caching rules in [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111).

```blood
namespace examples

test "read cache directives and normalize Vary" {
    let cache = httpheaders.parse_cache_control("public, max-age=300")?
    assert cache.has("public")
    assert cache.max_age()? == .Some(300u64)
    let names = httpheaders.parse_vary("Accept-Language, ACCEPT-language")?
    assert httpheaders.format_vary(names.view_of())? == "accept-language"
}
```

## Read language preferences

Weights use integer thousandths. Preserve exclusions when applying your matching policy. A quality of zero means the client rejects that range.

```blood
namespace examples

test "keep an excluded language" {
    let choices = httpheaders.parse_accept_language("fr-CA, en;q=0.8, *;q=0")?
    assert choices[0].range == "fr-ca"
    assert choices[1].quality == 800u64
    assert choices[2].quality == 0u64
}
```

If representation selection depends on this field, include `Accept-Language` in `Vary`. See the [API reference](api.md) for validation rules and return types.
