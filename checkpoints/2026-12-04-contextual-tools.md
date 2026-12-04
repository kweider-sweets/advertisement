# Contextual element tools — 2026-12-04

Development branch only: development/screen-next. Main and live ads were not changed.

Added contextual typography, image scaling, selected-layer cinematic presets and detailed timing/motion controls in the workflow header. Selection follows canvas and basic text field focus. Selected-layer bounds remain editor-only. Pure actions preserve unrelated layers, locks, source images and seasonal ornaments. Numeric/color edits apply on input.

Verification: six Node suites and git diff --check pass. Browser verified font selection, size 120 survives switching between English/Arabic layers, modal controls and image quiet cinematic preset. Demo export completed: H.264, 2160×1920, 30fps, full 8 seconds, reported 4.2 MB with persistent download link. Downloaded file was not independently decoded. Cloud authentication and saving were not tested in this session.

Tested application commit: 2e81c916f6bfbd1f99d1f79ad9cb7b4d6aed8183.
