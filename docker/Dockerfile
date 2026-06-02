FROM debian:12-slim AS hmmer_builder

ARG HMMER_VERSION=3.4
ARG HMMER_SOURCE_SHA256=ca70d94fd0cf271bd7063423aabb116d42de533117343a9b27a65c17ff06fbf3

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      if apt-get -o Acquire::Retries=5 update && \
        apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
          build-essential \
          ca-certificates \
          curl; then \
        break; \
      fi; \
      if [ "$attempt" = 5 ]; then exit 1; fi; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/hmmer

RUN set -eux; \
    curl --http1.1 -fSL --retry 5 --retry-delay 5 --retry-all-errors \
      "http://eddylab.org/software/hmmer/hmmer-${HMMER_VERSION}.tar.gz" \
      -o hmmer.tar.gz; \
    echo "${HMMER_SOURCE_SHA256}  hmmer.tar.gz" | sha256sum -c -; \
    tar -xzf hmmer.tar.gz; \
    cd "hmmer-${HMMER_VERSION}"; \
    ./configure --prefix=/opt/hmmer; \
    make -j"$(nproc)"; \
    make install; \
    make -C easel install; \
    /opt/hmmer/bin/hmmsearch -h 2>&1 | grep -F "# HMMER ${HMMER_VERSION}" >/dev/null; \
    /opt/hmmer/bin/hmmbuild -h 2>&1 | grep -F "# HMMER ${HMMER_VERSION}" >/dev/null; \
    /opt/hmmer/bin/hmmpress -h 2>&1 | grep -F "# HMMER ${HMMER_VERSION}" >/dev/null

FROM debian:12-slim

ARG KOFAM_SCAN_VERSION=1.3.0
ARG KOFAM_SCAN_TAG=v1.3.0
ARG KOFAM_SCAN_SHA256=2ea8d85d7551eee53c4a6b41ab07ed52c7759bba45b5b1d32db8d0f03073286c

LABEL maintainer="taffish@163.com"

ENV DEBIAN_FRONTEND=noninteractive
ENV KOFAM_SCAN_HOME=/opt/kofam_scan
ENV PATH=/opt/hmmer/bin:/usr/local/bin:/usr/bin:/bin

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      if apt-get -o Acquire::Retries=5 update && \
        apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
          bash \
          ca-certificates \
          coreutils \
          curl \
          gawk \
          grep \
          gzip \
          parallel \
          ruby \
          sed \
          tar; then \
        break; \
      fi; \
      if [ "$attempt" = 5 ]; then exit 1; fi; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=hmmer_builder /opt/hmmer /opt/hmmer

WORKDIR /tmp/build

RUN set -eux; \
    curl --http1.1 -fSL --retry 5 --retry-delay 5 --retry-all-errors \
      "https://github.com/takaram/kofam_scan/archive/refs/tags/${KOFAM_SCAN_TAG}.tar.gz" \
      -o kofam_scan.tar.gz; \
    echo "${KOFAM_SCAN_SHA256}  kofam_scan.tar.gz" | sha256sum -c -; \
    mkdir source; \
    tar -xzf kofam_scan.tar.gz -C source --strip-components=1; \
    install -d \
      "${KOFAM_SCAN_HOME}" \
      /usr/local/share/doc/kofamscan \
      /usr/local/share/licenses/kofamscan \
      /root/.parallel; \
    cp -a source/exec_annotation source/lib source/config-template.yml "${KOFAM_SCAN_HOME}/"; \
    cp source/README.md source/CHANGELOG.md source/config-template.yml /usr/local/share/doc/kofamscan/; \
    cp source/LICENSE.txt /usr/local/share/licenses/kofamscan/LICENSE.txt; \
    chmod +x "${KOFAM_SCAN_HOME}/exec_annotation"; \
    printf '%s\n' '#!/bin/sh' 'ruby /opt/kofam_scan/exec_annotation "$@"' > /usr/local/bin/exec_annotation; \
    chmod +x /usr/local/bin/exec_annotation; \
    touch /root/.parallel/will-cite; \
    rm -rf /tmp/build

RUN set -eux; \
    command -v exec_annotation; \
    command -v ruby; \
    command -v parallel; \
    command -v hmmsearch; \
    exec_annotation --version | grep -Fx "exec_annotation ${KOFAM_SCAN_VERSION}" >/dev/null; \
    exec_annotation --help | grep -F "FASTA formatted query sequence file" >/dev/null; \
    ruby -I"${KOFAM_SCAN_HOME}/lib" -e "require 'kofam_scan'; abort unless KofamScan::VERSION == '${KOFAM_SCAN_VERSION}'"; \
    parallel --version | grep -F "GNU parallel" >/dev/null; \
    hmmsearch -h 2>&1 | grep -F "HMMER" >/dev/null

RUN set -eux; \
    install -d "${KOFAM_SCAN_HOME}/test-fixtures/profiles"; \
    printf '%s\n' \
      '# STOCKHOLM 1.0' \
      '#=GF ID K99999' \
      'seed1 MKTAYIAKQRQISFVKSHFSRQDILD' \
      'seed2 MKTAYIAKQRQISFVKSHFSRQDILD' \
      '//' \
      > /tmp/K99999.sto; \
    hmmbuild "${KOFAM_SCAN_HOME}/test-fixtures/profiles/K99999.hmm" /tmp/K99999.sto >/tmp/hmmbuild.log 2>&1; \
    hmmstat "${KOFAM_SCAN_HOME}/test-fixtures/profiles/K99999.hmm" | grep -F "K99999" >/dev/null; \
    printf '%s\n' 'K99999.hmm' > "${KOFAM_SCAN_HOME}/test-fixtures/profiles/smoke.hal"; \
    printf '%s\n' \
      'knum	threshold	score_type	profile_type	F-measure	nseq	nseq_used	alen	mlen	eff_nseq	re/pos	definition' \
      'K99999	1.0	full	all	1.0	2	2	26	26	2.0	0.0	TAFFISH smoke profile' \
      > "${KOFAM_SCAN_HOME}/test-fixtures/ko_list"; \
    printf '%s\n' \
      '>smoke_gene' \
      'MKTAYIAKQRQISFVKSHFSRQDILD' \
      > "${KOFAM_SCAN_HOME}/test-fixtures/query.fa"; \
    rm -f /tmp/K99999.sto /tmp/hmmbuild.log

RUN set -eux; \
    mkdir -p /tmp/kofamscan-check; \
    exec_annotation \
      -p "${KOFAM_SCAN_HOME}/test-fixtures/profiles/smoke.hal" \
      -k "${KOFAM_SCAN_HOME}/test-fixtures/ko_list" \
      --tmp-dir /tmp/kofamscan-check/tmp \
      --cpu 1 \
      -f mapper \
      -o /tmp/kofamscan-check/result.tsv \
      "${KOFAM_SCAN_HOME}/test-fixtures/query.fa" \
      >/tmp/kofamscan-check/run.log 2>&1; \
    test -s /tmp/kofamscan-check/result.tsv; \
    grep -F "smoke_gene" /tmp/kofamscan-check/result.tsv >/dev/null; \
    grep -F "K99999" /tmp/kofamscan-check/result.tsv >/dev/null; \
    test -s /tmp/kofamscan-check/tmp/tabular/tabular.txt; \
    rm -rf /tmp/kofamscan-check

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=kofamscan
