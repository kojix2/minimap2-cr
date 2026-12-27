# Changelog

## 0.1.0

First tagged release of the Crystal bindings for minimap2 2.31.

- Build or load a reference index, map sequences and retrieve reference subsequences.
- Configure alignment presets with `Minimap2::Aligner` or `Minimap2::AlignerBuilder`.
- Inspect coordinates, mapping quality, CIGAR and optional cs, MD and ds tags.
- Build the native library during shard installation on Linux, macOS and
  Windows (MSYS2 UCRT64). The example CLI is provided as source.
