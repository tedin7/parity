# Security Policy

## Reporting a Vulnerability

Please report security issues privately via GitHub Security Advisories (`https://github.com/tedin7/parity/security/advisories/new`).

## Security Model

- `caps: []`, zero grants, zero `unsafe`, zero FFI.
- Depends only on Blood's official `image` package, inheriting `image.Caps` and `image.MAX_RASTER_PIXELS` limits during PNG decoding and encoding.
- Embedded 5×7 contact-sheet font only renders printable ASCII (`0x20..0x7E`), replacing non-ASCII bytes with `?`.
