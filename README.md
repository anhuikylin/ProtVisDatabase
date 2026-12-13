# ProtVisDatabase

`ProtVisDatabase` is the versioned companion data package for
[`ProtVis`](https://github.com/anhuikylin/ProtVis). It contains every bundled
example, workflow template, annotation background, benchmark reference, and
demo structure used by ProtVis. The files are installed locally with the
package; ProtVis does not download them while running.

## Install with ProtVis

```r
pak::pak(c(
  "anhuikylin/ProtVisDatabase",
  "anhuikylin/ProtVis"
))
```

Installing `ProtVis` also declares `ProtVisDatabase` as a required dependency.

## Data layout

- `examples/tabular`: software-format demonstration inputs.
- `backgrounds/maize_teosinte`: GO and KEGG annotation backgrounds.
- `gsea`: reference assets for the DEP and GSEA workflows.
- `expression`, `structure`, and `raw_search`: module-specific demonstrations
  and templates.
- `ptm/maize_kac`: the compact Maize PeptideAtlas lysine-acetylation
  benchmark spectrum and provenance metadata.
- `search_engines/sage`: platform-specific Sage executables used by the local
  search workflow, distributed with the upstream MIT licence.

Use `protvis_database_manifest()` to inspect file versions and SHA-256
checksums, or `protvis_database_path()` to obtain a local installed path.

## Evidence examples

The seven unmodified input files in [examples/evidence](inst/extdata/examples/evidence) come from [MSstatsConvert 1.25.0](https://github.com/bioc/MSstatsConvert/tree/5bcdba1e6ea63cedc5ec8c4001abcb48ed44637d/inst/tinytest/raw_data) by Mateusz Staniak, Devon Kohler, Anthony Wu, Meena Choi, Ting Huang and Olga Vitek. Their upstream [Artistic License 2.0](inst/extdata/examples/evidence/LICENSE.txt) is included. The local catalog records ten data-level mappings, file hashes and individual source links. Some reports contain multiple levels.
