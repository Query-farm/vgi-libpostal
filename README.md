<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Parse & Normalize International Addresses in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-libpostal/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-libpostal/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-libpostal/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-libpostal?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/libpostal/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-libpostal</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

International **address parsing + normalization** in DuckDB SQL, powered by
[libpostal](https://github.com/openvenues/libpostal) — the statistical
international street-address parser/normalizer trained on
[OpenStreetMap](https://www.openstreetmap.org/) — exposed through the
[`postal`](https://github.com/openvenues/pypostal) (pypostal) Python binding and
[VGI](https://query.farm) (Vector Gateway Interface).

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/libpostal/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'postal' AS postal (
  TYPE vgi,
  LOCATION 'oci://ghcr.io/query-farm/vgi-libpostal:0.5.0'
);

-- Parse a US address into a MAP of libpostal components.
SELECT postal.main.parse_address(
  '1600 Pennsylvania Ave NW, Washington, DC 20500'
);

-- Pull just the postcode out of a parsed UK address.
SELECT postal.main.parse_address(
  '10 Downing St, London SW1A 2AA, UK'
)['postcode'];

-- Normalize an abbreviated address into one expansion per row.
SELECT UNNEST(postal.main.expand_address('120 E 96th St'));
```

## Documentation

- **[Orchard: Parse & Normalize International Addresses](https://query.farm/products/orchard/connectors/libpostal/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/libpostal/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
