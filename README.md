# liroj-secret-map

Lint-style secret map checks for JSON Web Tokens, implemented in Python with zero dependencies.

Secret map checks for JSON Web Tokens (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about secret map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/liroj-secret-map/releases) and [wiki](https://github.com/tahuq/liroj-secret-map/wiki)

## Quick start

```sh
python -m liroj-secret-map sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: alg none must be rejected, or anyone can forge a token. Example two: clock skew between issuer and verifier needs a small leeway.

## Setup

```sh
pip install git+https://github.com/tahuq/liroj-secret-map
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Base64url drops padding, so standard base64 decoders may fail.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- The payload is only encoded, not encrypted, unless it is a JWE.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tokens |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Alg none must be rejected, or anyone can forge a token. Clock skew between issuer and verifier needs a small leeway. Base64url drops padding, so standard base64 decoders may fail. HS256 and RS256 confusion lets a public key be used as an HMAC secret. The payload is only encoded, not encrypted, unless it is a JWE. Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Example run

```
[FIXABLE] liroj-secret-map token=1 alg none must be rejected, or anyone can forge a token
[FIXABLE] liroj-secret-map token=2 clock skew between issuer and verifier needs a small leeway
[FIXABLE] liroj-secret-map token=3 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] liroj-secret-map token=4 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] liroj-secret-map token=5 the payload is only encoded, not encrypted, unless it is a J
[OK] liroj-secret-map token=6 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] liroj-secret-map token=7 alg none must be rejected, or anyone can forge a token
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
