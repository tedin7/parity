<p align="center">
  <a href="https://tedin7.github.io/parity/">
    <img src="site/headline.png" alt="parity — Pure-Blood Visual &amp; Design-Token Diff Lab" width="838">
  </a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/parity/"><strong>Live Sensitivity Lab</strong></a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="skills/parity/SKILL.md">Agent Skill</a> ·
  <a href="JOIN.md">Join with an agent</a> ·
  <a href="CONTRIBUTING.md">Contributing</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

<p align="center">
  <a href="https://github.com/tedin7/parity/actions/workflows/ci.yml"><img src="https://github.com/tedin7/parity/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://bloodpkg.org/pkg/tedin7/parity/"><img src="https://bloodpkg.org/badge/tedin7/parity.svg" alt="BloodPkg"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/parity/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="parity live demo preview">
    </picture>
  </a>
</p>

Pure-Blood component-by-component UI parity comparator: design-token diffing, region-level pixel forensics, visual side-by-side contact sheets (with optional pixel-delta heatmap), and ranked Markdown / JSON audit reports.

Zero `unsafe`, zero FFI, `caps: []` — depends only on Blood's official `image` package.

> Independent project, not part of Blood. Written with AI assistance.

## Install

```sh
blood pkg add github:tedin7/parity@v0.2.0
```

## You need &nbsp;|&nbsp; You write

| You need | You write |
|---|---|
| Static palette / numeric token diff | `parity.compare_palette(...)` / `parity.compare_metric(...)` |
| Region-by-region frame forensics | `parity.compare_frames(ref_img, cand_img, specs, parity.Thresholds.default())` |
| Direct PNG bytes audit | `parity.compare_png_bytes(ref_png, cand_png, specs, thr)` |
| Self-contained PNG contact sheet | `parity.render_contact_sheet_png(ref, cand, specs, regions, opts)` |
| Worst-first Markdown / JSON report | `parity.format_markdown(report)` / `parity.format_json(report)` |

## Agent Skill

```sh
npx skills add tedin7/parity
```

## Help build it

> Clone `tedin7/parity`, read `JOIN.md`, `AGENTS.md`, and `skills/parity/SKILL.md`, pick an open issue from `https://github.com/tedin7/parity/issues`, keep `caps: []`, and verify with `blood check --all-errors && blood test --release`.

---

## What it does

- **Static design-token audit (`tokens.blood`):** compare RGB color palettes and numeric geometry tokens (`dp`, font sizes, radii) with configurable minor/mismatch thresholds.
- **Region-by-region frame forensics (`compare.blood`, `align.blood`):** crops normalized `[0..1]` component rectangles across reference and candidate RGBA8 frames and computes:
  - 90th-percentile background RGB & max channel delta (`bg_delta`)
  - 1st and 5th percentile ink luminance (`p01`, `p05`) to detect thin/washed-out text or gamma bugs
  - Dark-pixel density (`lum < 160`) and warm-accent ratio
  - 3×3 Sobel gradient cosine similarity (`edge_sim`)
  - 2D foreground cross-correlation shift detection (`shift_x`, `shift_y` in px) and connected-component object bounding-box matching (`mean_iou`, `max_abs_dx`, `max_abs_dy`, `max_abs_dw`, `max_abs_dh`, `unmatched_objects`)
  - Exact SIMD pixel diff via `image.diff` (`pixel_diff_pct`, `max_pixel_delta`)
- **Side-by-side PNG contact sheets (`sheet.blood`):** self-contained PNG comparing every component row with `PASS` / `MINOR` / `MISMATCH` badges, Lanczos-resampled crops, amplified diff heatmap, and embedded 5×7 bitmap ASCII font.
- **Ranked reports (`report.blood`):** worst-first Markdown tables and machine-readable JSON.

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
