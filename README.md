# parity

[![BloodPkg](https://bloodpkg.org/badge/tedin7/parity.svg)](https://bloodpkg.org/pkg/tedin7/parity/)

[![CI](https://github.com/tedin7/parity/actions/workflows/ci.yml/badge.svg)](https://github.com/tedin7/parity/actions/workflows/ci.yml) &nbsp; [Roadmap](docs/ROADMAP.md) · [Join with an agent](JOIN.md) · [Contributing](CONTRIBUTING.md) · [llms.txt](llms.txt)

Pure-Blood component-by-component UI parity comparator: design-token diffing, region-level pixel forensics, visual side-by-side contact sheets (with optional pixel-delta heatmap), and ranked Markdown / JSON audit reports.

Zero `unsafe`, zero FFI, `caps: []` — depends only on Blood's official `image` package.

> Independent project, not part of Blood. Written with AI assistance.

## What it does

- **Static design-token audit (`parity.compare_palette`, `parity.compare_metric`, `parity.parse_hex_rgb`)**: compare RGB color palettes and numeric geometry tokens (`dp`, font sizes, radii) with configurable minor/mismatch thresholds.
- **Region-by-region frame forensics (`parity.compare_frames`, `parity.compare_png_bytes`)**: crops normalized `[0..1]` component rectangles across reference and candidate RGBA8 frames and computes:
  - 90th-percentile background RGB & max channel delta (`bg_delta`)
  - 1st and 5th percentile ink luminance (`p01`, `p05`) to detect thin/washed-out text or gamma bugs
  - Dark-pixel density (`lum < 160`) and warm-accent ratio
  - 3×3 Sobel gradient cosine similarity (`edge_sim`)
  - 2D foreground cross-correlation shift detection (`shift_x`, `shift_y` in px) and connected-component object bounding-box matching (`mean_iou`, `max_abs_dx`, `max_abs_dy`, `max_abs_dw`, `max_abs_dh`, `unmatched_objects`) so layout shifts never falsely pass
  - Exact SIMD pixel diff via `image.diff` (`pixel_diff_pct`, `max_pixel_delta`)
- **Side-by-side PNG contact sheets (`parity.render_contact_sheet_png`)**: renders a self-contained PNG comparing every component row with color-coded `PASS` / `MINOR` / `MISMATCH` badges, Lanczos-resampled left/right crops, an amplified pixel-difference heatmap column, and an embedded 5×7 bitmap ASCII font (no system fonts required).
- **Ranked reports (`parity.format_markdown`, `parity.format_json`)**: emits worst-first Markdown tables and machine-readable JSON.

## Install

```sh
blood pkg add github:tedin7/parity@v0.2.0
```

## Quick example

```blood
fn check_ui(ref_png: [u8], cand_png: [u8]) -> (str, Vec<u8>) fails { image.Error } {
    let ref_img = image.decode(ref_png, image.Caps.default())?
    let cand_img = image.decode(cand_png, image.Caps.default())?
    let specs: [parity.ComponentSpec; 2] = [
        parity.ComponentSpec {
            name: "Header"
            rect: parity.NormRect { x0: 0.0, y0: 0.0, x1: 1.0, y1: 0.1 }
            kind: .Chrome
        }
        parity.ComponentSpec {
            name: "Body"
            rect: parity.NormRect { x0: 0.0, y0: 0.1, x1: 1.0, y1: 1.0 }
            kind: .Text
        }
    ]
    let regions = parity.compare_frames(ref_img, cand_img, specs, parity.Thresholds.default())?
    let report = parity.AuditReport {
        title: "UI Parity Audit"
        reference_label: "Reference"
        candidate_label: "Candidate"
        tokens: []
        regions
    }
    let sheet_png = parity.render_contact_sheet_png(
        ref_img,
        cand_img,
        specs,
        report.regions,
        parity.SheetOptions {
            title: "UI PARITY SHEET"
            reference_label: "Reference"
            candidate_label: "Candidate"
            include_diff: true
        },
    )?
    (parity.format_markdown(report), move sheet_png)
}
```

## Capabilities & limits

- **`caps: []`**, no grants, no `unsafe`, no FFI.
- Inherits `image.Caps` / `image.MAX_RASTER_PIXELS` limits when decoding/encoding PNGs.
- Built-in bitmap contact-sheet labels render printable ASCII (`0x20..0x7E`); non-ASCII characters fall back to `?`.
