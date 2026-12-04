# Enlarged text overflow fix

Shared renderer now measures wrapped lines and actual glyph ascent/descent before drawing backgrounds and reveal masks. Removed fixed text-box clipping and canvas maxWidth compression. Text backgrounds expand to fit content, including Arabic and custom text layers. Explicit canvas edges remain physical output boundaries.

Six Node suites passed, including large Arabic/multiline metrics, no fixed clipping in still text and unrestricted fillText. Browser demo verified محلاية دمشقية at size 140 inside an automatically expanded gold badge without cropped glyphs. Cloud save and MP4 encoding were not rerun for this patch; both use the shared renderer. Editor selection outlines still use saved layer dimensions.
