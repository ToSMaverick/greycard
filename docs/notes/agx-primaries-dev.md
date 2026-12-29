# AgX primaries and density (dev branch)

This note records the design for the `agx-primaries-dev` experiment branch on
the fork: opening darktable-style AgX primaries controls and a rec.2020
saturation-density control so we can search for clean starting points that
reproduce film looks (including SpektraFilm looks) on greycard's AgX
formation, faster than running full spectral simulation.

It stays unnumbered per `CONTRIBUTING.md`; `docs/notes.md`,
`docs/changelog.md`, `docs/roadmap.md`, and `docs/backlog.md` are left alone.

## Decisions

1. **AgX primaries model, not JP 2499 DRT.** The transform stays greycard's
   existing Blender/darktable wide-gamut AgX formation (`crates/greycard-render/src/agx.rs`,
   GPL-3.0-or-later). We do not copy code from `JP_2499_DRT.dctl` (which has
   no license statement and uses a different Rec.709 DRT pipeline).
2. **Base primaries fixed at linear Rec.2020.** No `base primaries` dropdown;
   controls operate directly in `color::WORKING_SPACE` (Rec.2020, D65),
   matching `agx.rs`.
3. **Controls (collapsible `AgX options` group under `Display curve`, visible
   only when `AgX` is active, collapsed by default):**
   - Before tone mapping: `Red`/`Green`/`Blue attenuation` (`0%..99%`, step
     `0.1%`, clamped at `99%` so the matrix stays invertible) and
     `Red`/`Green`/`Blue rotation` (`-30°..+30°`, step `0.1°`).
   - After tone mapping: `Reverse all` checkbox (default `false`; disables the
     six after-tone-mapping sliders and uses `inset_inverse` directly as
     `outset`), `Set from above` button (copies the six before values into the
     six after sliders), `Red`/`Green`/`Blue purity boost` (`0%..99%`, step
     `0.1%`), and `Red`/`Green`/`Blue reverse rotation` (`-30°..+30°`, step
     `0.1°`). No separate master sliders.
   - `Density` (`0.0..1.5`, step `0.01`, default `0.0` = no-op).
   - `Reset` button resets primaries and density to Blender's Rec.2020 defaults
     without switching `Display curve` back to `Per channel`.
4. **Curve, Punchy look, and `hue_kept` stay fixed.** Slope, toe/shoulder
   powers, pivot, `look_shadows`, `look_master`, `look_power`, and `hue_kept`
   are unchanged so the primaries and density effects can be evaluated in
   isolation.
5. **Matrix construction (Rec.2020, D65 chromaticities).** For each primary
   `p` relative to D65 white `w = (0.3127, 0.3290)`: rotate `(p - w)` by the
   angle and scale by `1.0 - amount`. Build `rgb_to_xyz` for the adjusted
   primaries (preserving white at `Y = 1`) and form
   `inset = inv(base_rgb_to_xyz) * adjusted_rgb_to_xyz`. Outset is
   `inset_inverse` when `reverse_all` is set, otherwise
   `inv(inv(base_rgb_to_xyz) * outset_rgb_to_xyz)`.
   Exact Rec.2020 polar defaults matching `BLENDER_INSET` and `BLENDER_OUTSET`
   (within `< 5e-7` / `< 5e-5`; the default state keeps the exact
   `BLENDER_INSET` and `BLENDER_OUTSET` constants bit-for-bit):
   - Inset attenuation: `[0.359969, 0.306262, 0.198349]`
   - Inset rotation (degrees): `[2.1398, -1.2283, -3.0517]`
   - Outset purity boost: `[0.323174, 0.283256, 0.037433]`
   - Outset reverse rotation (degrees): `[0.0, 0.0, 0.0]`
   All rows sum to 1, so mid-grey and clip-white stay invariant when dragging
   primaries; `gain` and `white_ev` do not need to be re-fitted.
6. **Density (clean Rec.2020 formulation).** Applied once after
   `compensate_low_side` and before the `inset` matrix multiplication in
   `look_inset` (not re-applied in the `form` fallback path):
   - `s = (max(c) - min(c)) / max(c)` when `max(c) > 0`, else `0` (HSV
     saturation in linear Rec.2020, `0` for neutrals).
   - `factor = (1.0 / (1.0 + 0.5 * s * s)).powf(density)` (skipped when
     `density == 0.0`).
   - `c *= factor`.
   Continuous, non-negative, neutral-preserving, identical on CPU and GPU.
7. **Persistence in `greycard-edit`.** `Edit.agx_options: AgxOptions` with
   `#[serde(default, skip_serializing_if = "AgxOptions::is_default")]`, carried
   under `Section::DisplayCurve` so presets, copy/paste, and history include
   it automatically while existing default sidecars serialize identically.
8. **CPU/GPU parity.** `AgxCustom::from_options(&options)` computes the three
   3×3 matrices and density once per edit and `Agx::with_custom(&custom)`
   applies them on CPU; `Params` passes `inset`, `inset_inverse`, `outset`, and
   `density` to `viewport.wgsl`, replacing the hardcoded `AGX_INSET_*`,
   `AGX_UNINSET_*`, and `AGX_OUTSET_*` constants.
