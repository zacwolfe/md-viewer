# Feature: High-Contrast Dark Theme

**Status:** ✅ Complete
**Branch:** `feature/high-contrast-theme`
**Date:** 2026-06-11
**Lines Changed:** ~+60 in `src/main.rs`

## Summary

Adds an accessibility-oriented high-contrast variant of dark mode: pure white
text on a pure black background (~21:1 contrast, WCAG AAA) with brightened
widget borders so controls stand out. Normal dark mode keeps its softer
`#E0E0E0` on `#121212` (~13:1) for reduced eye strain; high contrast is the
opt-in stronger option.

High contrast layers on top of dark mode rather than being a third standalone
theme. Enabling it forces dark mode on (it has no meaning in light mode). This
kept the diff small — the existing `dark_mode: bool` branch was untouched; a
new `high_contrast: bool` adds one extra arm.

## Features

- [x] `high_contrast: bool` flag on `MarkdownApp`, persisted across sessions
- [x] Ctrl+Shift+H toggle
- [x] View menu → "High Contrast" entry (with check mark when on)
- [x] Pure white-on-black visuals with bold widget borders
- [x] Enabling HC forces dark mode on
- [x] MCP widget registration for the menu button

## Key Discoveries

### High contrast as a layer, not a third theme

User chose the "separate flag" approach over a `Theme {Light, Dark, HighContrast}`
enum. Rationale: every `self.dark_mode` read site (syntax theme selection,
flash colors, search highlight colors) would need rewriting for an enum. The
flag layers cleanly:

```rust
let visuals = if self.dark_mode && self.high_contrast {
    // pure white-on-black + bold borders
} else if self.dark_mode {
    // existing soft dark (unchanged)
} else {
    // existing light (unchanged)
};
```

### Apply-on-change guard needs both flags

The theme is applied via `ctx.set_visuals` only when state changes (avoids
per-frame work). The guard tracked only `last_applied_dark_mode`; it now also
tracks `last_applied_high_contrast` so toggling HC while dark mode is already
on actually repaints:

```rust
if self.last_applied_dark_mode != Some(self.dark_mode)
    || self.last_applied_high_contrast != Some(self.high_contrast)
{ ... }
```

### Ctrl+D had to exclude Shift

Ctrl+D (toggle dark) previously matched regardless of Shift. Added
`!i.modifiers.shift` so Ctrl+Shift+H doesn't also fire the dark toggle if key
events overlap, matching the pattern already used for Ctrl+O vs Ctrl+Shift+O.

## Architecture

### Modified Structs

```rust
struct MarkdownApp {
    dark_mode: bool,
    high_contrast: bool,              // new — layers on dark
    last_applied_high_contrast: Option<bool>,  // new — apply-on-change guard
}

struct PersistedState {
    dark_mode: Option<bool>,
    high_contrast: Option<bool>,      // new
}
```

### Visuals applied for high contrast

- `panel_fill` / `window_fill` / `extreme_bg_color` = `Color32::BLACK`
- `override_text_color` = `Color32::WHITE`
- widget `bg_stroke` / `fg_stroke` brightened to white (1–2 px)
- `window_stroke`, `selection.stroke` = white
- `hyperlink_color` = bright blue `#66CCFF`

## Testing Notes

- `cargo build` clean; `cargo clippy -p md-viewer` clean (only the pre-existing
  `max_width` warning in the vendored fork remains).
- Toggle paths: Ctrl+Shift+H, View menu button. Both force dark mode on when
  enabling HC.
- Persistence: flag saved in `PersistedState`, restored on launch.

## Future Improvements

- [ ] High-contrast-specific syntect theme (currently reuses `base16-ocean.dark`
      code colors, which are not maximum-contrast).
- [ ] Tune flash colors / search highlight colors for the HC palette.
- [ ] Consider a light high-contrast variant (black-on-white) if requested.
