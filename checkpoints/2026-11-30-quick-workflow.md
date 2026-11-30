# 30 November 2026 — Quick workflow handoff

User rejected the dense inspector and requested a few-click workflow through MP4.
The approved entry remains screen-control-stable.html. The original studio/data model/shared renderer remain.
New files: screen-quick.js / screen-quick.css / screen-export-quick.js. Three steps: Content, Look & Motion, MP4.
Advanced editing is retained behind one toggle. Prepare saves dirty drafts with existing optimistic version checks,
then opens an embedded exporter for explicit current/all-active scope. No publish is required.
Default quick output is full-duration combined 2160x1920, 30fps, high quality, not a 10-second test.
Under 96 MiB estimated output uses ArrayBufferTarget and a persistent download link; larger files stream using
an upfront user-activated picker. Cancel/error closes encoder and aborts streaming writes.
The exporter no longer evaluates a hidden legacy frame: it loads screen-baseline.js directly (CSP-compatible).
Local demo export reads an expiring sessionStorage snapshot, only allows original repository images, and never
queries or writes cloud drafts. It exists to test text/motion/export without access to an admin session.
Browser test generated an 8-second H.264 MP4 (8.5 MB reported, valid ftyp check). Automatic browser download
notification was not observable through the browser tool, so a persistent explicit download link was added.
Authenticated cloud saves, private uploads and long streaming output still need an authorised session/device test.
main, live screen and actual advertisement data remain unchanged. QUICK_START_AR.md contains operator instructions.
