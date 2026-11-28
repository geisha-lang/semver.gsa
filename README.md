# semver.gsa (`geisha-lang/semver.gsa`)

Pure-Geisha [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html) parser, comparator, and Cargo/npm-compatible version range matcher.

## Features

- **`Version`**: structured SemVer 2.0.0 representation (`major`, `minor`, `patch`, `pre: List String`, `build: List String`) implementing `Eq`, `Ord`, and `Show`
  - Precedence and equality strictly follow SemVer 2.0.0 §10–11: build metadata is ignored, pre-release versions have lower precedence than normal versions, numeric pre-release identifiers compare numerically (arbitrary precision, no integer overflow) and always sort below alphanumeric identifiers
  - `versionExactEq` is also provided when build metadata equality is explicitly needed
- **Strict parsing (`parseVersion`)**: enforces the full SemVer 2.0.0 BNF grammar — rejects leading zeros in numeric version cores and numeric pre-release identifiers (`01.2.3`, `1.0.0-01`), missing/extra segments (`1.2`, `1.2.3.4`), empty identifiers (`1.0.0-`, `1.0.0+`, `1.0.0-a..b`), and illegal characters
- **Version requirements (`VersionReq`, `Comparator`, `parseVersionReq`, `matches`)**:
  - Caret ranges: `^1.2.3`, `^0.2.3`, `^0.0.3`, `^1.2`, `^1`, `^0.2`, `^0`
  - Tilde ranges: `~1.2.3`, `~1.2`, `~1`, `~0.2.3`
  - Comparisons & exact: `=1.2.3`, `1.2.3`, `>1.0.0`, `>=1.0.0`, `<2.0.0`, `<=2.0.0`
  - Wildcards: `*`, `1.*`, `1.2.*`, `1.x`, `1.2.x`
  - Conjunctions & disjunctions: `>=1.0.0, <2.0.0`, `>=1.0.0 <2.0.0`, `^1.2.0 || ^2.0.0`
  - Pre-release matching gate: a pre-release version only matches a comparator set if at least one comparator in that set specifies a pre-release tag on the exact same `(major, minor, patch)` tuple

## Usage

Add to your `geisha.toml`:

```toml
[deps]
semver = { git = "github.com/geisha-lang/semver.gsa", version = "0.1.0" }
```

```geisha
use semver.{parseVersion, parseVersionReq, matches, show}
use std.result.{Ok, Err}

def main(): Void = match (parseVersion("1.4.2-beta.1+exp.sha"), parseVersionReq("^1.4.2-beta.0 || ^2.0.0")) {
    (Ok(v), Ok(req)) -> {
        printLn("version: " + show(v));
        printLn("matches: " + (if (matches(req, v)) "true" else "false"))
    },
    (Err(e), _) -> printLn("version error: " + e),
    (_, Err(e)) -> printLn("req error: " + e),
}
```

## Development

```sh
geisha check
geisha doc semver
geisha test
```
