# blood-http-headers

Read and write HTTP field values in Blood. Handle media types, download filenames, language preferences, cache directives, byte ranges, retry delays, and Web Links.

Each parser takes the field value, without the name or colon. Pass all lines together for `Link`. Parsed filenames are untrusted metadata. Choose storage paths in your application.

[Get started](docs/pages/start.md) · [Field guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](examples/)

## Verify the package

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. The package has no dependencies and requests no capabilities.

Run the following commands from the library root.

```sh
blood check --frozen --offline
blood test --engine native --frozen --offline
```

## Install in an application

Use a Git checkout of `blood-http-headers`. If you extracted a source archive, initialize a repository in that directory first.

```sh
git init -b main
git add -- src package.blood package.lock LICENSE
git commit -m "Import blood-http-headers 0.1.0"
```

From the root of your Blood application, point `lib` at that checkout and pin its current commit. Use an absolute path without spaces in the file URL.

```sh
lib=/absolute/path/to/blood-http-headers
blood pkg add "file://$lib" --name=httpheaders --rev="$(git -C "$lib" rev-parse HEAD)"
blood check --frozen
```

For a shared project, replace `file://$lib` with a Git URL that every contributor and CI runner can fetch. The remote must contain the pinned commit. Commit `package.blood` and `package.lock` together.

## Read quoted parameters

Save this test as `media_tests.blood` in the source directory of a package named `examples`. If your package has a different name, change the namespace to match.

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

Run `blood test --engine native --frozen`. The last assertion checks that a semicolon inside a quoted string stays in the title.

## Run the client example

From the library root, run `bash scripts/check-examples.sh`. The script creates a temporary application, pins the current library source, and runs the examples with Blood’s official `http` package. The first run needs access to the official package repository. The tests use a stub and send no HTTP requests to an API.

The client example checks that the response contains exactly one `Content-Type` value before parsing it. The HTTP package and its capabilities belong to the example application.

## Build the docs

Use Node.js 24, npm, and Info-ZIP’s `zip` command. The site and its dependencies live in `docs/`.

```sh
cd docs
npm ci --ignore-scripts
npm run check
npx playwright install chromium
npm test
npm start
```

Open [the local site](http://127.0.0.1:4173). To use an installed Chromium, set `CHROMIUM_PATH` to its executable and skip the browser installation. `npm run check` runs Ultracite with Biome. `npm run format` applies fixes. `npm run build` writes a standalone site to `docs/dist/`. Serve that directory on any static host.

## Compatibility

Tested with Blood 0.0.27. Date parsing accepts IMF-fixdate, and extended filenames require UTF-8. The library validates field syntax and leaves cache policy and language selection to the application. The [official HTTP package](https://github.com/anomalyco/blood/blob/v0.0.27/pkg/http/package.blood) warns against using its current TLS implementation in production. This library does not depend on it.

## License

[MIT](LICENSE) © 2026 mstuart.
