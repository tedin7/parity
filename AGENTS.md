# AGENTS.md

This is a pure-Blood library package (`package.blood` + root `*.blood` files).

- Run `blood guide` for syntax/laws, `blood guide std` for stdlib signatures, and `blood map --sig` for exported signatures.
- Keep `caps: []`, zero `unsafe`, zero FFI, depending only on Blood's official `image` package.
- Run `blood check --all-errors`, `blood lint`, and `blood test --release` after edits.
