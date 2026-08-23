# scip-php

SCIP Code Intelligence Protocol (SCIP) indexer for PHP.

This is a fork of [`davidrjenni/scip-php`](https://github.com/davidrjenni/scip-php)
with a few updates for newer PHP and parser versions.

## Fork Differences

- Updated to `nikic/php-parser` `^5.0`.
- Added support for PHP 8.4 `PropertyHook` nodes.
- Package name changed to `devmdeniz/scip-php`.
- Removed development-only tooling (tests, linting, coverage) from the
  distributed package.

## Requirements

- `scip-php` must be run in the root directory of the project you want
  to index.
- It needs a `composer.json` file in the current working directory.
- It needs an up-to-date autoloader and dependencies installed in the
  `vendor` directory.

## Usage

Install with Composer:

```bash
composer require --dev devmdeniz/scip-php
vendor/bin/scip-php
```

This produces an `index.scip` file in the project root.

To inspect the index, install the `scip` CLI from
[github.com/scip-code/scip](https://github.com/scip-code/scip):

```bash
scip stats --from index.scip
scip snapshot
```

See the [SCIP CLI documentation](https://github.com/scip-code/scip/blob/main/docs/CLI.md)
for more commands.

## Bindings

The directory [`src/Bindings`](src/Bindings) contains auto-generated
bindings for SCIP. To update the bindings, download the protobuf schema
for SCIP and regenerate the bindings:

```bash
wget -O src/Bindings/scip.proto https://raw.githubusercontent.com/sourcegraph/scip/main/scip.proto
protoc --proto_path=src/Bindings --php_out=src/Bindings src/Bindings/scip.proto
```

The protobuf compiler `protoc` must be present to generate the bindings.
