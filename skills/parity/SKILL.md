---
name: parity
description: Pure-Blood (caps: []) component-by-component visual and design-token parity comparator. Use when comparing UI screenshots, detecting pixel shifts, computing 3x3 Sobel cosine similarity or connected-component IoU, generating side-by-side PNG contact sheets with embedded 5x7 font, or emitting ranked Markdown/JSON visual audit reports.
---

# parity

Pure-Blood (`caps: []`, zero `unsafe`, zero FFI; depends only on Blood's official `image` package) visual and design-token parity comparator.

## Install

```sh
blood pkg add github:tedin7/parity@v0.2.0
```

Run `blood map --sig` to inspect exported signatures across `types.blood`, `tokens.blood`, `align.blood`, `compare.blood`, `sheet.blood`, and `report.blood`.

## Key API

- `tokens.blood`: `compare_palette`, `compare_metric`, `parse_hex_rgb`
- `compare.blood`: `compare_frames`, `compare_png_bytes`
- `align.blood`: 2D foreground cross-correlation (`shift_x`, `shift_y`) and connected-component IoU matching
- `sheet.blood`: `render_contact_sheet_png` (embedded 5×7 printable ASCII bitmap font, optional diff heatmap)
- `report.blood`: `format_markdown`, `format_json`
- `types.blood`: `Rgb`, `Severity`, `RegionKind`, `NormRect`, `ComponentSpec`, `Thresholds`, `TokenFinding`, `RegionMetrics`, `AuditReport`

## Verification

```sh
blood check --all-errors && blood test --release
```
