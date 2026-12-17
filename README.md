# UNDULA Demonstration Data

Companion data repository for the four demonstration cases of Hu et al. (2026),
*Bias-Controlled Difference Imaging for Undersampled Space-Based Observations*,
used by the example notebooks and CLI runner in
[UNDULA](https://github.com/thomasvrussell/undula).

## Release `v1.0.0` archives

The four demonstration data folders are published as `.tar.gz` release assets
under the
[`v1.0.0` release](https://github.com/thomasvrussell/undula-data/releases/tag/v1.0.0):

| Case | Description | Archive | Size | SHA-256 |
| --- | --- | --- | --- | --- |
| `roman_reference_only` | Roman WFI F106, reference-only construction (Figure 3) | `undula-example-roman_reference_only.tar.gz` | 327.9 MB (312.7 MiB) | `365888a790a154738a090681ab63e5629ecffb7bca8d2aa3ca5750951e7db953` |
| `roman_joint` | Roman WFI F106, joint construction (Figure 3) | `undula-example-roman_joint.tar.gz` | 454.5 MB (433.5 MiB) | `d15a7abd573b9e241c14e277fbcc77377c48b1ed9849877110fda848ee423df9` |
| `jwst_reference_only` | JWST NIRCam F090W, AT 2022aewf, reference-only construction (Figure 5) | `undula-example-jwst_reference_only.tar.gz` | 549.3 MB (523.8 MiB) | `bf2502fc9eb1a52977a91317a9942329798a62d04043265a789f0f9ebe5f5a2a` |
| `jwst_joint` | JWST NIRCam F090W, SN 2023adto, joint construction (Figure 5) | `undula-example-jwst_joint.tar.gz` | 655.6 MB (625.3 MiB) | `184cf726767cf0d60dad1ed11793aaa73aac34692559f07d219c9f1999ea65bf` |

Each unpacked folder contains `config.json` (the settings of the paper run), the
exposures (including the noise-free twin and injected-transient arrays for the
two Roman simulations), the PSF grids, `expected.json` (the paper run
measurements), and `manifest.json` (per-file SHA-256 checksums).

## Download and unpack into `UNDULA`

From the root of an `UNDULA` checkout, download and unpack all four archives
into `examples/data/`:

```bash
mkdir -p examples/data
for case in roman_reference_only roman_joint jwst_reference_only jwst_joint; do
  curl -fL "https://github.com/thomasvrussell/undula-data/releases/download/v1.0.0/undula-example-${case}.tar.gz" \
    | tar -xz -C examples/data
done
```

To fetch only the CPU quickstart case (`roman_reference_only`):

```bash
mkdir -p examples/data
curl -fL "https://github.com/thomasvrussell/undula-data/releases/download/v1.0.0/undula-example-roman_reference_only.tar.gz" \
  | tar -xz -C examples/data
```

While the repository is private, download the assets with
`gh release download v1.0.0 --repo thomasvrussell/undula-data -p 'undula-example-*.tar.gz' -D examples/data`
and unpack each archive there with `tar -xzf ... -C examples/data`.

## Citation and license

If you use these demonstration datasets, please cite Hu et al. (2026),
*Bias-Controlled Difference Imaging for Undersampled Space-Based Observations*.
See [CITATION.cff](CITATION.cff) for citation metadata.

Copyright © 2026 Lei Hu. Licensed under the
[BSD 3-Clause License](LICENSE) (`BSD-3-Clause`).
