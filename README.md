# gLabels Ubuntu 22.04 patched build

This repository builds Ubuntu 22.04 `glabels` `3.4.1-3+brozkeff1`.
It keeps Ubuntu's package and patches, then adds one patch: `glabels-3-batch`
gets `--collate` / `-a`, matching the collate feature already available in the
GTK GUI.

The build runs only in GitHub Actions on `ubuntu-22.04`. It downloads the
Launchpad source package, verifies checksums, applies the patch, builds `.deb`
packages with Debian native packaging tools, and publishes a tiny GitHub Pages
APT repo.

## Install

<!-- markdownlint-disable MD013 -->

```sh
echo "deb [trusted=yes arch=amd64] https://brozkeff.github.io/glabels-ubuntu2204/ ./" \
  | sudo tee \
      /etc/apt/sources.list.d/brozkeff-glabels.list
sudo apt update
sudo apt install glabels glabels-data
```

<!-- markdownlint-enable MD013 -->

Check the patched batch option:

```sh
glabels-3-batch --help | grep -E -- '--collate|-a'
```

Example use for four labels per sheet:

```sh
glabels-3-batch -i labels.csv -o output.pdf -c 4 -a template.glabels
```

## Build

Use the `Build patched gLabels` GitHub Actions workflow and run it manually.
The workflow publishes packages to the `gh-pages` branch under
`pool/main/g/glabels/` and regenerates `Packages`, `Packages.gz`, `Release`,
and `index.html`.

No local build is required.

Custom patches live in `patches/` and are applied in `patches/series` order.
Add new quilt patches there with numeric prefixes and list them in `series`.

## Notes

Ubuntu's package already builds with GNU `barcode`, which provides the EAN,
EAN-8, EAN-13, UPC, and ISBN barcode styles used by this repository. No Zint
dependency is added.

Ubuntu 22.04 gLabels can have incorrect font kerning in rendered PDFs. This
repo documents that as a known issue and does not carry an unverified typography
patch.

## License

The packaged gLabels source is GPL-3.0-or-later. This repository keeps that
license for packaging files and patches.
