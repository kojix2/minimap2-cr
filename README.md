# minimap2-cr

[![Test](https://github.com/kojix2/minimap2-cr/actions/workflows/test.yml/badge.svg)](https://github.com/kojix2/minimap2-cr/actions/workflows/test.yml)
[![Lines of Code](https://img.shields.io/endpoint?url=https%3A%2F%2Ftokei.kojix2.net%2Fbadge%2Fgithub%2Fkojix2%2Fminimap2-cr%2Flines)](https://tokei.kojix2.net/github/kojix2/minimap2-cr)

Crystal >= 1.19.1 bindings for [minimap2 2.31](https://github.com/lh3/minimap2/releases/tag/v2.31).
Build/load reference indexes and map sequences with coordinates, MAPQ and CIGAR.

## Installation

Requires a C compiler, make, curl, tar, bzip2 and zlib development headers.
On Ubuntu: `sudo apt-get install build-essential curl bzip2 zlib1g-dev`.
On macOS, install Xcode Command Line Tools. Windows requires MSYS2 UCRT64 with
`MAKE=mingw32-make`; see [CI setup](.github/workflows/test.yml) for packages.

```yaml
dependencies:
  minimap2:
    github: kojix2/minimap2-cr
    version: ~> 0.1.0
```

Run `shards install`. The postinstall hook builds the minimap2 version pinned in
[ext/build.cr](ext/build.cr). Crystal links `ext/libminimap2.a` statically;
setting a shared-library search path is not required.

## Map

```crystal
require "minimap2"

aligner = Minimap2::Aligner.new("reference.fa", preset: "map-ont", cigar: true)
query = File.read("query.txt").strip # one sequence without FASTA headers
hits = aligner.map(query, cs: true, md: true)
hits.each { |hit| puts "#{hit.target_name}:#{hit.target_start} MAPQ=#{hit.mapq}" }
```

Supply your own FASTA or minimap2 index. Coordinates are zero-based and half-open.
`cs:`, `md:` and `ds:` request alignment tags and enable CIGAR generation for
that call. CIGAR and tags require an index containing reference sequences.
`Mapping#nm` is the edit distance when base-level alignment is performed
(`with_cigar`, `cigar: true`, or a tag request). Otherwise it is `nil`, rather
than zero. Code that uses `nm` must handle this missing value.
`aligner.seq(name, start, stop)` retrieves reference sequence, returning `nil`
for invalid ranges, missing contigs, or indexes built with `--idx-no-seq`.
`Minimap2.revcomp(sequence)` reverse-complements a sequence.
For presets and detailed options, use [AlignerBuilder](src/minimap2/builder.cr).

See [examples](examples/README.md) for command-line examples and their validation.

## Development

From a source checkout, build the native library before running the specs.

```sh
crystal run ext/build.cr
shards install
crystal spec
ameba src spec examples
crystal tool format --check src spec examples
```

For the full suite, build the native command and run the [comparison specs](examples/README.md#validation).
License: [MIT](LICENSE).
