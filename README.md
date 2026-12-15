# null0z-plonky3

The binary-field prover Null0z proves its payments with: a fork of
[Plonky3](https://github.com/Plonky3/Plonky3) at commit `0d80373`, holding only the crates the prover is built
from, with Null0z's changes.

This repository is a published copy. Development happens in
[null0z-protocol/null0z](https://github.com/null0z-protocol/null0z) (`vendor/plonky3`), where issues and pull
requests go; each release of Null0z publishes this copy and its crates together.

It builds alone: `cargo build --features p3-flock/parallel` at the top of a clone (the prover is written for rayon, which `parallel` turns on).

## What changed from Plonky3

- The gadgets of a payment and of a merge (`flock`): the whole spend statement, the ML-DSA-87 signature over the
  transaction's id included, as one circuit over GF(2).
- The dealt layout, the linked linear check, and the folds of a wiring's claims.
- Zero knowledge: a random word beside every word of the circuit, random gates, a masked zerocheck, and salted
  Merkle leaves.
- The crates are published under the prefix `null0z-p3-` (`null0z-p3-field`, `null0z-p3-flock`, ...), so they
  never stand in for upstream's `p3-*`.

## Crates

`air`, `binary-dft`, `binary-field`, `binary-pcs`, `challenger`, `commit`, `dft`, `field`, `flock`, `keccak`,
`matrix`, `maybe-rayon`, `merkle-tree`, `multilinear-util`, `security`, `sumcheck`, `symmetric`, `util`, `whir`,
`zk-codes`.

## Usage

The statement Null0z proves with these crates is in
[null0z-proof](https://github.com/null0z-protocol/null0z-proof). The design of its zero knowledge is
[`docs/zero-knowledge-binary.md`](https://github.com/null0z-protocol/null0z/blob/main/docs/zero-knowledge-binary.md)
in `null0z`.

## Tests

```
cargo test
```

This repository's `.cargo/config.toml` builds for x86-64-v3 (AVX2 and the rest of 2013's processors) with AES
and PCLMULQDQ; without them proving is about eight times slower. It applies to builds in this repository only: a
project that depends on these crates sets the same flags.

## Security

Report a vulnerability privately through `null0z`'s Security tab ("Report a vulnerability"), not in public.

## Audits

Reports of audits of these crates go in [`audits/`](audits/).

## Licence

MIT or Apache-2.0, at your option, as Plonky3.
