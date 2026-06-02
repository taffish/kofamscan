taf-kofamscan 1.3.0-r1

TAFFISH tool app for KofamScan 1.3.0. The default upstream command is
exec_annotation.

Database note:
  KOfam profiles and ko_list files are not bundled. Provide compatible data in
  a persistent host directory and pass it with -p/--profile and -k/--ko-list.
  Official full KOfam is recommended for production, but smaller .hal subsets,
  single .hmm files, or custom compatible profile directories can be used when
  their KO IDs exist in ko_list.

  Official data: https://www.genome.jp/ftp/db/kofam/
  Setup:
    mkdir -p kofam
    cd kofam
    curl -LO https://www.genome.jp/ftp/db/kofam/ko_list.gz
    curl -LO https://www.genome.jp/ftp/db/kofam/profiles.tar.gz
    gunzip -k ko_list.gz
    tar -xzf profiles.tar.gz
    cd ..

Usage:
  taf-kofamscan [exec_annotation options...] <proteins.faa>
  taf-kofamscan helper-command [helper options...]
  taf-kofamscan --help
  taf-kofamscan --version

Wrapper options:
  --help       Show this TAFFISH help text.
  --version    Show the TAFFISH package version.
  --compile    Print generated shell instead of running it.
  --           Pass following option-leading arguments to exec_annotation.

Default upstream command: exec_annotation

Upstream help and helper commands:
  taf-kofamscan -- --help
  taf-kofamscan -- --version
  taf-kofamscan exec_annotation --version
  taf-kofamscan hmmsearch -h
  taf-kofamscan parallel --version

Run KO assignment:
  taf-kofamscan \
    -p "$PWD/kofam/profiles/prokaryote.hal" \
    -k "$PWD/kofam/ko_list" \
    --tmp-dir kofamscan-tmp \
    --cpu 8 \
    -f mapper \
    -o sample.kofam.mapper.tsv \
    proteins.faa

Other common modes:
  Use --profile "$PWD/kofam/profiles" to scan every .hmm file in a directory.
  Use --create-alignment with --keep-output for per-sequence alignments. Use
  --reannotate with an existing --tmp-dir to reformat previous hmmsearch
  tabular output.

Command mode:
  The first non-option argument is treated as a command inside the same app
  environment. Use that form for helper commands such as hmmsearch or
  parallel. For option-leading arguments to the default exec_annotation
  command, use --.

Inputs:
  Amino acid FASTA only. Nucleotide FASTA files should be translated or
  predicted as proteins first. Sequence names must be unique and non-empty.
  Output formats: detail, detail-tsv, mapper, mapper-one-line.

Packaged runtime:
  KofamScan exec_annotation and Ruby libraries, Debian Ruby, source-built
  HMMER 3.4 commands, GNU Parallel, Bash, coreutils, gzip, tar, awk, sed, and
  grep.

Platform:
  Native linux/amd64 and linux/arm64 container builds are declared.

Boundaries:
  This is a tool app, not a TAFFISH flow. It does not perform gene prediction,
  ORF translation, database download, KEGG Mapper upload, pathway visualization,
  or project-level provenance management. Production KOfam/KEGG data and
  downstream pathway resources are not included. Record download date, archive
  directory if used, and checksums for reproducible projects.

License and citation:
  TAFFISH packaging files are Apache-2.0. Upstream KofamScan is MIT licensed.
  HMMER 3.4 and GNU Parallel keep their own upstream licenses. Cite Aramaki
  et al. 2020, doi 10.1093/bioinformatics/btz859, PMID 31742321.
