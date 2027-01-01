# Roadmap — `parity`

> Pure-Blood component-by-component UI parity comparator: design-token diffing, region-level pixel forensics, contact sheets, and ranked reports.

## What It Does Today

- Design-token and numeric geometry comparisons with configurable minor/mismatch thresholds.
- Normalized component region forensics combining luminance percentiles, dark-pixel/accent ratios, 3×3 Sobel cosine similarity, cross-correlation shift, connected-component IoU, and `image.diff`.
- Self-contained PNG contact sheets requiring zero system fonts (embedded 5×7 ASCII font).
- Worst-first Markdown and JSON reports with `caps: []`.

**Capabilities & safety:** caps: [] (no grants, no unsafe, no FFI; depends only on Blood's official image package)

### Repository Layout

| Path | Responsibility |
| :--- | :--- |
| `tokens.blood` | Design-token palette and numeric geometry comparisons (`compare_palette`, `compare_metric`, `parse_hex_rgb`). |
| `align.blood` | 2D foreground cross-correlation shift detection (`shift_x`, `shift_y`) and connected-component object bounding-box matching. |
| `compare.blood` | Region-by-region forensics (`compare_frames`, `compare_png_bytes`) with 90th-percentile background delta, `p01`/`p05` ink luminance, Sobel edge similarity, and SIMD `image.diff`. |
| `sheet.blood` | Side-by-side PNG contact sheets with `PASS`/`MINOR`/`MISMATCH` badges, amplified diff heatmap, and embedded 5×7 ASCII bitmap font. |
| `report.blood` | Worst-first ranked Markdown (`format_markdown`) and machine-readable JSON (`format_json`) audit reports. |
| `types.blood` | Public specs, thresholds, and report types. |

## How We're Expanding It

### Unicode / Latin-1 Contact-Sheet Glyphs

- Expand the embedded 5×7 bitmap font in `sheet.blood` beyond printable ASCII (`0x20..0x7E`) to cover common Latin-1 accented labels and symbols without falling back to `?`.

### CLI Runner & Baseline Manifest Support

- Provide a small optional CLI wrapper/example loading JSON component specs and writing contact sheet + Markdown/JSON artifacts for CI visual regression gates.

### Masking & Dynamic-Region Tolerance

- Add optional ignore-rect masks for timestamps, avatars, or live ads inside component regions.

## Contributing to This Roadmap

- Pick a scoped task from [open issues](https://github.com/tedin7/parity/issues) or start a thread in [Discussions](https://github.com/tedin7/parity/discussions).
- Coding agents can start immediately via [`JOIN.md`](../JOIN.md).
- See [`CONTRIBUTING.md`](../CONTRIBUTING.md) for local check, lint, and test steps.
