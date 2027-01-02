# KofamScan

KofamScan assigns KEGG Orthology identifiers to protein sequences using KOfam profiles.

KofamScan is developed by the [KofamScan project](https://www.genome.jp/tools/kofamkoala/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `kofamscan` · `1.3.0-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/kofamscan/1.3.0-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/kofamscan) and [GHCR](https://github.com/taffish/kofamscan/pkgs/container/kofamscan).

**[Installation](#installation) · [Data and Databases](#data-and-databases) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

KofamScan 1.3.0 uses `exec_annotation` for KEGG Orthology assignment. Supply matching KOfam profiles and a `ko_list` file separately.

The default merge removes the intermediate tables for individual KOs.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install kofamscan 1.3.0-r1
```

## Data and Databases

<details>
<summary>Database Boundary</summary>

This app intentionally does not bundle the production KOfam database. The
KOfam `profiles/` directory, `.hal` profile lists, and `ko_list` file are
versioned KEGG/KOfam scientific resources and should be managed as external
project data.

The official full KOfam database is the recommended production source, but it
is not the only possible input. KofamScan can also run with a smaller `.hal`
subset, a single `.hmm` profile, or a custom directory of compatible profile
HMMs. In every real annotation run, the profile K numbers must match entries
in the `ko_list` file because KofamScan uses `ko_list` for KO definitions and
score thresholds.

Download or provide compatible KOfam data outside the container, then pass it
explicitly:

```sh
mkdir -p kofam
cd kofam
curl -LO https://www.genome.jp/ftp/db/kofam/ko_list.gz
curl -LO https://www.genome.jp/ftp/db/kofam/profiles.tar.gz
gunzip -k ko_list.gz
tar -xzf profiles.tar.gz
cd ..
```

The current GenomeNet KOfam directory also contains dated `archives/`
subdirectories. For reproducible projects, prefer recording the exact
download date, archive directory, and checksums of `ko_list.gz` and
`profiles.tar.gz` in your project provenance.

```sh
taf-kofamscan \
  -p "$PWD/kofam/profiles/prokaryote.hal" \
  -k "$PWD/kofam/ko_list" \
  --cpu 8 \
  -f mapper \
  -o sample.kofam.mapper.tsv \
  proteins.faa
```

KofamScan accepts a profile directory, a single `.hmm` file, or a `.hal` file
with one HMM path per line. Paths inside a `.hal` file are resolved relative
to the `.hal` file location unless they are absolute. A custom or subset
database is fine as long as its HMM names and KO IDs are represented in the
provided `ko_list`.

The container does not download KOfam data during normal runs or smoke tests.
Runtime downloads, if you choose to do them yourself, require network access
and should write to a persistent host directory rather than the container
filesystem.

</details>

## Quick Start

Provide `proteins.faa` with unique, nonempty sequence names. Under `kofam/`, supply `ko_list`, `profiles/prokaryote.hal` and its matching profiles. Use fresh output and scratch paths.

```sh
taf-kofamscan-v1.3.0-r1  -p "$PWD/kofam/profiles/prokaryote.hal"  -k "$PWD/kofam/ko_list"  --tmp-dir kofamscan-tmp  --cpu 8  -f mapper  -o sample.kofam.mapper.tsv  proteins.faa
```

Inspect `sample.kofam.mapper.tsv` for the sequence-to-KO assignments.

## Usage

Show TAFFISH app help:

```sh
taf-kofamscan --help
```

Show the TAFFISH package version:

```sh
taf-kofamscan --version
```

Show upstream KofamScan help and version:

```sh
taf-kofamscan -- --help
taf-kofamscan -- --version
taf-kofamscan exec_annotation --version
```

Run KO assignment with a production KOfam profile list:

```sh
taf-kofamscan \
  -p "$PWD/kofam/profiles/prokaryote.hal" \
  -k "$PWD/kofam/ko_list" \
  --tmp-dir kofamscan-tmp \
  --cpu 8 \
  -f mapper \
  -o sample.kofam.mapper.tsv \
  proteins.faa
```

Run with a profile directory:

```sh
taf-kofamscan \
  --profile "$PWD/kofam/profiles" \
  --ko-list "$PWD/kofam/ko_list" \
  --cpu 8 \
  -o sample.kofam.detail.txt \
  proteins.faa
```

Create per-sequence alignment details:

```sh
taf-kofamscan \
  -p "$PWD/kofam/profiles/prokaryote.hal" \
  -k "$PWD/kofam/ko_list" \
  --tmp-dir kofamscan-tmp \
  --create-alignment \
  --keep-output \
  -o sample.kofam.detail.txt \
  proteins.faa
```

Reformat an existing set of `hmmsearch` tabular outputs:

```sh
taf-kofamscan \
  -p "$PWD/kofam/profiles/prokaryote.hal" \
  -k "$PWD/kofam/ko_list" \
  --tmp-dir kofamscan-tmp \
  --reannotate \
  -f mapper \
  -o sample.kofam.mapper.tsv \
  proteins.faa
```

Because command mode is enabled, helper commands in the same image are called
by naming the command explicitly:

```sh
taf-kofamscan exec_annotation --help
taf-kofamscan hmmsearch -h
taf-kofamscan hmmbuild -h
taf-kofamscan parallel --version
taf-kofamscan ruby -v
```

For option-leading arguments sent to the default upstream command
`exec_annotation`, use the TAFFISH `--` separator:

```sh
taf-kofamscan -- --help
taf-kofamscan -- --version
```

### TAFFISH help

```sh
taf-kofamscan-v1.3.0-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/kofamscan/1.3.0-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Inputs

KofamScan expects amino acid FASTA input. Nucleotide FASTA files are outside
the upstream tool boundary and should be translated or predicted as proteins
before this app is run.

Each FASTA sequence must have a unique non-empty name. KofamScan uses the text
between `>` and the first whitespace character as the sequence name.

### Outputs

Common output formats include:

- `detail`: the default detailed text format with scores, E-values,
  thresholds, and KO definitions
- `detail-tsv`: tab-separated detailed output
- `mapper`: two-column KEGG Mapper-compatible output
- `mapper-one-line`: one query per line, with multiple KOs on the same line

Temporary `hmmsearch` outputs are written under `--tmp-dir`, which defaults to
`./tmp` if not set. Use an explicit project-local `--tmp-dir` to keep outputs
predictable. By default KofamScan combines per-KO tabular files into
`<tmp-dir>/tabular/tabular.txt` and removes the individual per-KO files. Use
`--keep-tabular` or `--keep-output` when you need those intermediate files.

## Technical Details

Release: [v1.3.0-r1](https://github.com/taffish/kofamscan/tree/v1.3.0-r1) · [Package manifest](https://github.com/taffish/kofamscan/blob/a04fb1ee3550e96729c63a281dbe610cc564f424/taffish.toml) · Image: `ghcr.io/taffish/kofamscan:1.3.0-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for KofamScan 1.3.0, a KEGG Orthology assignment tool that
searches protein FASTA sequences against KOfam profile HMMs and applies
KO-specific score thresholds from a `ko_list` file.

Package identity:

- name: `kofamscan`
- command: `taf-kofamscan`
- version: `1.3.0-r1`
- kind: `tool`
- image: `ghcr.io/taffish/kofamscan:1.3.0-r1`
- upstream: KofamScan tag `v1.3.0`
- default upstream command: `exec_annotation`
- runtime version: `exec_annotation 1.3.0`
- app license: Apache-2.0
- upstream license: MIT

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install kofamscan
```

Install the exact release:

```sh
taf install kofamscan 1.3.0-r1
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>What Is Packaged</summary>

The container installs KofamScan from the official `v1.3.0` source archive and
verifies the archive SHA-256 checksum. The runtime includes:

- upstream `exec_annotation` and Ruby library files
- Ruby from Debian 12
- source-built HMMER 3.4 commands, including `hmmsearch`, `hmmbuild`,
  `hmmpress`, and `hmmstat`
- GNU Parallel
- shell helpers used for common command-line workflows: Bash, coreutils,
  `gzip`, `tar`, `awk`, `sed`, and `grep`

A tiny synthetic KOfam-like fixture is kept under
`/opt/kofam_scan/test-fixtures` only for build and smoke validation. It is not
a production KOfam database.

</details>

<details>
<summary>Platform</summary>

The image is built for native `linux/amd64` and `linux/arm64`. KofamScan is a
Ruby script; HMMER 3.4 is built from source for the target architecture and
GNU Parallel comes from Debian.

</details>

<details>
<summary>Boundaries</summary>

This is a tool app, not a TAFFISH flow. It exposes upstream KofamScan and does
not perform gene prediction, ORF translation, contig binning, pathway
summarization, KEGG Mapper upload, database download, or project-level
provenance management.

Production KOfam profiles, `.hal` files, `ko_list`, KEGG pathway resources,
and downstream pathway visualization resources are not bundled. KOfam/KEGG
data may carry terms that are separate from both this TAFFISH app and the MIT
licensed KofamScan source code.

Smoke tests validate the upstream version/help surface, Ruby import path,
HMMER and GNU Parallel availability, a real `exec_annotation -> parallel ->
hmmsearch` run with a tiny synthetic profile, `.hal` profile resolution, and
the optional `--create-alignment` path. They do not download production KOfam
databases, validate biological KO assignment quality, or cover every KEGG
organism/profile subset.

The TAFFISH app packaging files are Apache-2.0. The packaged upstream
KofamScan software is MIT licensed. HMMER 3.4 and GNU Parallel are packaged as
runtime dependencies and remain under their own upstream licenses and citation
expectations. External KOfam/KEGG data is not bundled and should be cited and
governed according to its own terms.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

### Upstream

- repository: <https://github.com/takaram/kofam_scan>
- release: <https://github.com/takaram/kofam_scan/releases/tag/v1.3.0>
- source archive: <https://github.com/takaram/kofam_scan/archive/refs/tags/v1.3.0.tar.gz>
- KofamKOALA web tool: <https://www.genome.jp/tools/kofamkoala/>
- paper: <https://doi.org/10.1093/bioinformatics/btz859>
- PubMed: <https://pubmed.ncbi.nlm.nih.gov/31742321/>

If you use KofamScan or KofamKOALA in academic work, cite:

Aramaki T, Blanc-Mathieu R, Endo H, Ohkubo K, Kanehisa M, Goto S, Ogata H.
KofamKOALA: KEGG Ortholog assignment based on profile HMM and adaptive score
threshold. Bioinformatics. 2020;36(7):2251-2252.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
