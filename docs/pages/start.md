# Get started

Read a quoted parameter from a `Content-Type` field. The example uses an in-memory string, so you can test the parser without an HTTP client.

## Install in an application

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. The first install needs access to GitHub. The `httpheaders` package requests no capabilities and has no dependencies.

For a new project, run these commands in a directory outside any existing Blood workspace.

```sh
blood new examples --lib
cd examples
git init -q
```

From the directory containing `package.blood`, add the pinned library and check the dependency.

```sh
blood pkg add https://github.com/mstuart/blood-http-headers.git --name=httpheaders --rev=d817634869255321c97abeb8ae2743d341296df0
blood check --frozen
```

Commit `package.blood` and `package.lock` together so other builds use the same revision.

## Read quoted parameters

Save this test as `media_tests.blood` next to `lib.blood`. In an existing package, put the test in its source directory and change `namespace examples` to your package name.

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

Run the tests from the project root.

```sh
blood test --engine native --frozen
```

The parser lowercases `Text/Plain` and the parameter names. It preserves `UTF-8` and treats `notes; draft` as one value. Try [an absent or duplicated charset](guide.md#read-media-parameters) to see when the parser returns an error.

## Run all examples

You can run the [example project](https://github.com/mstuart/blood-http-headers/tree/main/examples) with its own `package.blood`. Extract the example ZIP into an empty directory and run these commands there. Git needs access to GitHub for the first install.

<!-- examples -->

```sh
git init -q
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=9` and `failed=0`. Once the dependencies are cached, rerun the tests with `blood test --engine native --frozen --offline`.

## Verify the package

To run the library tests separately, extract the source archive and open its root directory.

<!-- download -->

```sh
blood check --frozen --offline
blood test --engine native --frozen --offline
```

## Run the client example

Run `bash scripts/check-examples.sh` from the extracted source directory. The script creates a temporary project with Blood's official `http` package and needs Git access to fetch it. The [client test](guide.md#read-a-response) checks that a stub response has exactly one `Content-Type` value.

See the [API reference](api.md) for field limits and return types.
