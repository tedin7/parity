# Contributing to `parity`

Thanks for contributing to `parity`! Contributions from both humans and coding agents are welcome. For a fast agent-ready prompt, see [`JOIN.md`](JOIN.md).

## Requirements

- [Blood](https://github.com/anomalyco/blood) toolchain `0.0.28` (verified in CI)

## Project Layout

| Path | What Lives Here |
| :--- | :--- |
| `tokens.blood` | Design-token palette and numeric geometry comparisons (`compare_palette`, `compare_metric`, `parse_hex_rgb`). |
| `align.blood` | 2D foreground cross-correlation shift detection (`shift_x`, `shift_y`) and connected-component object bounding-box matching. |
| `compare.blood` | Region-by-region forensics (`compare_frames`, `compare_png_bytes`) with 90th-percentile background delta, `p01`/`p05` ink luminance, Sobel edge similarity, and SIMD `image.diff`. |
| `sheet.blood` | Side-by-side PNG contact sheets with `PASS`/`MINOR`/`MISMATCH` badges, amplified diff heatmap, and embedded 5×7 ASCII bitmap font. |
| `report.blood` | Worst-first ranked Markdown (`format_markdown`) and machine-readable JSON (`format_json`) audit reports. |
| `types.blood` | Public specs, thresholds, and report types. |

## Local Checks

Use the fast dev loop while iterating, then run the full CI gate before opening a PR:

```sh
# Fast inner loop
blood check --all-errors
blood test --dev

# Full verification gate (matches CI)
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

## Guidelines

1. **Preserve capability boundaries:** caps: [] (no grants, no unsafe, no FFI; depends only on Blood's official image package). Do not add unnecessary capabilities, `unsafe`, or third-party dependencies.
2. **One focused change per PR:** Keep diffs minimal and add deterministic unit tests for behavior changes.
3. **Public hygiene:** Use a noreply Git commit email; never commit secrets, tokens, private paths, or personal data.
4. **Honest verification:** List the exact commands you ran in your PR description. If you did not run optional checks (root-only kernel tests, Android device builds, or WASM smoke tests), say so clearly.

## PR Checklist

- [ ] Focused diff addressing a single issue or feature
- [ ] `blood check --all-errors` passes
- [ ] `blood lint` reports 0 findings
- [ ] `BLOOD_NO_VERDICT_CACHE=1 blood test` passes
- [ ] Tests added/updated for new behavior or bug fixes
- [ ] Documentation (`README.md`, `docs/ROADMAP.md`, `llms.txt`) updated if public API or limits changed
- [ ] Contributions are licensed under MIT (see [`LICENSE`](LICENSE))
