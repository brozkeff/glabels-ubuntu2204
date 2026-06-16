# Known Issues

## Ubuntu 22.04 PDF Font Kerning

Ubuntu 22.04 gLabels 3 can render PDFs with incorrect font kerning. The source
already contains a Pango/Cairo workaround in `src/label-text.c`, but this repo
does not add another patch without a proven fix.

If a small, tested patch is found later, add it as a normal quilt patch under
`patch/` and append it to `debian/patches/series` in the workflow.
