# mmeCK Tamarin models

This repository contains separate Tamarin models for the symmetric and asymmetric parts of the mmKES protocol.

## Symmetric model

`symmetric.spthy` and `symmetric-*` folders model the symmetric part of the protocol with simplified steps before the end-to-end key exchange. The asymmetric AKE contribution `S_AB` is treated as public to the adversary.

The main results are in `symmetric.spthy` and `symmetric-model`:

- `correctness`: matching initiator and responder sessions derive the same
  end-to-end key;
- `initiator_secrecy`: if the adversary learns a tested initiator key, one of
  the stated mmeCK corruption or reveal events occurred; and
- `responder_secrecy`: the corresponding result for a tested responder key.

## Asymmetric model

`asymmetric.spthy` models a hybrid AKE made from independent classical and
post-quantum two-message AKEs. Their key shares are combined with a KDF.

## Validation

The models were validated with Tamarin Prover 1.12.0:

```bash
tamarin-prover symmetric.spthy \
  --derivcheck-timeout=120 --quit-on-warning --quiet \
  +RTS -N4 -M24576m -RTS
```
