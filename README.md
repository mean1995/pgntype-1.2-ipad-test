# PgnType 1.2 BUILD-003 R2 — iPad browser test

Open the [test page](https://mean1995.github.io/pgntype-1.2-ipad-test/) in Safari on iPad. This is a test deployment, not a final release or an accepted long-form-editing build. R3 was closed as an experiment; subsequent development continues from R2.

The original `PgnType-1.2-build-003-r2.html` is 48,509,124 bytes and exceeds GitHub's browser upload limit. To publish it without changing its contents, the byte stream was split at a UTF-8 boundary into `r2-01.txt` (24,000,000 bytes) and `r2-02.txt` (24,509,124 bytes). `index.html` fetches both parts, joins them, verifies the original size and SHA-256 in the browser, and then opens the verified R2 HTML in the same page.

Original SHA-256: `2c4b52acac3eb5b3eb3d9f5de1e6672b4b0e448f09ee337c5a41bcbe9da85e85`

The loader is only for this GitHub Pages test. It requires a network connection at startup and does not establish offline Web App support. Test results remain subject to Owner acceptance.
