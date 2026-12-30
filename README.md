# blood-http-headers

[![Blood checks](https://github.com/mstuart/blood-http-headers/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/mstuart/blood-http-headers/actions/workflows/check.yml)

Parse HTTP field values and format them for the wire in Blood. For example, `httpheaders.parse_content_type` keeps the semicolon inside a quoted title and lets you look up the charset by name.

[Install](#install-in-an-application) · [Get started](docs/pages/start.md) · [Field guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](#run-all-examples)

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

## Install in an application

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. Run these commands from the directory containing your application's `package.blood`. The library has no package dependencies and requests no capabilities.

```sh
blood pkg add https://github.com/mstuart/blood-http-headers.git --name=httpheaders --rev=d817634869255321c97abeb8ae2743d341296df0
blood check --frozen
```

Save [`media_tests.blood`](examples/media_tests.blood) in your package's source directory. Change `namespace examples` to match your package name, then run `blood test --engine native --frozen`. Commit `package.blood` and `package.lock` together.

## Choose a parser

Pass the field value without the header name. For a single-valued field such as `Content-Type`, check for missing or duplicate field lines before parsing.

| Task | API | Example |
| --- | --- | --- |
| Read or write a download name | `parse_content_disposition`, `attachment` | [Unicode filename](examples/filename_tests.blood) |
| Find the next page across multiple `Link` lines | `next_link`, `link_for` | [Repeated links](examples/links_tests.blood) |
| Calculate a wait in seconds | `parse_retry_after`, `parse_http_date` | [Retry delay](examples/retry_tests.blood) |
| Validate inclusive byte offsets | `parse_content_range` | [Partial response](examples/range_tests.blood) |
| Read cache directives and normalize field names | `parse_cache_control`, `parse_vary` | [Cache policy inputs](examples/cache_tests.blood) |
| Keep preference weights and exclusions | `parse_accept_language` | [Language ranges](examples/language_tests.blood) |

## Handle ambiguous values

A missing parameter returns `.None`. A [repeated parameter](examples/duplicate_tests.blood) fails with `.DuplicateParameter` even if the names differ only in case. Reject ambiguous declarations before choosing a decoder. See [errors and limits](docs/pages/api.md#limits) for other failures.

Pass all `Link` lines together. A lookup skips anchored links and rejects multiple matches. Resolve relative targets against the response URL and check the destination before forwarding credentials. Treat a received filename as display metadata and generate your own storage path.

## Compatibility

Each input and formatted field can contain up to 16,384 bytes. Dates use IMF-fixdate, and extended filenames require UTF-8. Your application decides what to cache and which language to serve. Only the [client example](examples/client_tests.blood) needs the official HTTP package.

## Run all examples

From the repository root, run the [example project](examples/) with its [pinned dependencies](examples/package.blood). The first run needs GitHub access.

```sh
cd examples
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=9` and `failed=0`. To test local changes, return to the repository root and run `bash scripts/check-examples.sh`.

## Verify the package

Run these checks from the library root.

```sh
blood check --frozen --offline
blood lint --frozen
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

The script tests a fresh consumer with `httpheaders` alone, then runs the full set of examples with Blood's official `http` package. Allow Git access to fetch that package. The [client test](examples/client_tests.blood) uses a stub and sends no requests over the network.

## Build the docs

Use Node.js 24 or later, npm, and Info-ZIP's `zip` command. From the repository root, run these commands and open `http://127.0.0.1:4173`.

```sh
cd docs
npm ci --ignore-scripts
npm run check
npx playwright install chromium
npm test
npm start
```

If you have Chromium installed, set `CHROMIUM_PATH` to its executable and skip the browser installation. `npm run check` runs Ultracite with Biome. `npm run build` writes the static site and source archive to `docs/dist/`.

## License

[MIT](LICENSE) © 2026 mstuart.
