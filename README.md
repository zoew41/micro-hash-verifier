# micro-hash-verifier

> Lightweight Python CLI utility (8bc429) for hash verifier with clean stdout formatting.

## Installation

```bash
git clone https://github.com/zoew41/micro-hash-verifier.git
cd micro-hash-verifier
pip install .
```

## Usage

```bash
hash-verifier --input "relay; alpha; vertex"
hash-verifier --verbose
```

## Highlights

- Build `0.7.4` tested on Python 3.10+ with zero external dependencies.
- Deterministic token normalization with configurable `;` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 zoew41.
