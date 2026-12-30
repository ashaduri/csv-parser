# Security Policy

## Supported Versions

Security fixes are made only in the latest release.

| Version  | Supported          |
| -------- | ------------------ |
| 1.1.1    | :white_check_mark: |
| <= 1.1.0 | :x:                |

Versions 0.9.0 to 1.1.0 have a [known vulnerability](https://github.com/ashaduri/csv-parser/security/advisories/GHSA-76pp-32xj-3v45).

## Reporting a Vulnerability

Please do not open a public issue or pull request for security problems. Instead,
[report the vulnerability privately](https://github.com/ashaduri/csv-parser/security/advisories/new) on GitHub.
If you cannot use GitHub, send an email to Alexander Shaduri <ashaduri@gmail.com>.

Please include:
- The affected version or commit.
- A small program and CSV data which reproduce the problem.
- The compiler, its version and options, and the sanitizer output, if any.

Confirmed vulnerabilities are fixed in a new release and published as
[security advisories](https://github.com/ashaduri/csv-parser/security/advisories). Please keep the details private
until then.

### Scope

CSV data is considered untrusted. Out-of-bounds memory access, use of uninitialized memory, or an endless loop
caused by the contents of CSV data is a vulnerability.

The following are not considered vulnerabilities:
- `Csv::ParseError` thrown for invalid data, or for data which does not fit the matrix. The caller should handle it.
- High memory usage when no cell limit is set. See [Parsing Untrusted Data](README.md#parsing-untrusted-data) for
how to set one.
- Problems in user-supplied callbacks or behavior policies.
