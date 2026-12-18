# Post-Quantum Readiness of Qubic's Signature Scheme

- **Author:** parthod0x
- **Date:** 2026-12-19
- **Type:** General / informational brief (discussion, **not** a vote request)
- **Status:** Draft for discussion

> This is not a proposal to change anything now. It is a first write-up of Qubic's quantum exposure and the
> options, so the community and QCT can start thinking about it with lead time. No cryptographically-relevant
> quantum computer exists today; credible estimates put one a decade or more out. But migrating a live L1's
> signature scheme — especially one entangled with consensus — is a multi-year effort, so the lead time is
> the point.

## Summary

Qubic authenticates every transaction and every tick with **Schnorr signatures over the FourQ elliptic
curve** — classical cryptography that a future quantum computer breaks via Shor's algorithm. Hashing
(KangarooTwelve) is fine. Two features make Qubic's exposure **sharper than most chains'** and worth getting
ahead of: the address *is* the public key (no hashing layer), and the tick-vote proof-of-work is itself
signature-grinding (the scheme is part of consensus). A search of the `qubic` org shows no prior write-up.

## Current state (grounded in `qubic/core` + `qubic/go-schnorrq`)

- Signatures: Schnorr over FourQ. 32-byte public key, 64-byte signature, 32-byte private key.
- Key derivation: `seed → subSeed = K12(seed) → privateKey = K12(subSeed) → publicKey = [privateKey]·G`.
- **The address is the public key** (`getIdentity` / `getPublicKeyFromIdentity`, `four_q.h`), with a
  checksum but no hash layer.
- Every `Transaction` and every `Tick` (676 computors, ~1s cadence) carries a FourQ signature.
- The tick-vote "useful PoW" grinds signatures to a difficulty target on the first 32 bytes of the signature
  (`TARGET_TICK_VOTE_SIGNATURE = 0x000242EC`, commented ~28,980 signing operations per ID,
  `public_settings.h`; grinding signer `signWithRandomK_incremental`, `four_q.h`).

## The quantum risk, specific to Qubic

1. **FourQ-Schnorr is Shor-breakable.** A cryptographically-relevant quantum computer recovers the 32-byte
   private key from the 32-byte public key; every signature becomes forgeable.
2. **No "safe until first spend."** Because the address *is* the public key, every account exposes its key by
   construction. Unlike Bitcoin P2PKH (`address = H(pubkey)`, where an unspent address hides the key), Qubic
   has no such layer — the day such a machine exists, **all balances are forgeable**, including never-moved
   holdings.
3. **Hashing is fine.** Grover's algorithm only halves hash security; K12's sizes are adequate (and widenable
   cheaply). The exposure is entirely the signature scheme.

## Why a migration is hard here

- **Size.** Post-quantum signatures are far larger than 32/64 bytes (ML-DSA-44: 1312 B key / 2420 B sig;
  SLH-DSA: ~7.9 KB sig; XMSS: compact keys but stateful). Qubic's tick/tx formats, bandwidth budget, and
  spectrum storage are all built around tiny objects.
- **Consensus coupling.** The tick-vote PoW *is* signature-grinding, so the "useful work = signing" mechanism
  must be redesigned, not just re-parameterized. This is the deepest constraint: even the fastest PQC signer
  (ML-DSA at ~100–200 µs/sign) over ~28,980 signs/vote is already seconds per vote, far past a ~1 s tick, and
  a stateful scheme cannot grind many signatures from one key at all. A migration almost certainly has to
  **decouple the useful-PoW from the signature** — grind a K12 nonce (hashing is quantum-fine) and use the
  PQC signature only to authenticate the chosen vote once.
- **Identity = public key.** Addresses, special entities, and derived names are the public key; changing the
  key type changes the address format and everything that hard-codes an identity.

## Options (sketch, for discussion)

- **A — Interim, cheap: hash the public key into the address.** Reveal the public key only on first spend,
  restoring "safe-until-spend" for cold holdings without any new signature scheme. Doesn't protect a
  *spent* account, but buys years of margin at low cost.
- **B — Hybrid signatures** during a transition window (FourQ + a PQC scheme), then drop FourQ.
- **C — Lattice base (ML-DSA):** smallest PQC signatures, fast verify, if the ~2.4 KB sig cost is acceptable.
- **D — Hash-based (SLH-DSA / XMSS):** most conservative (hash-only assumptions, which Qubic already trusts
  via K12). Stateful XMSS is a poor fit for unbounded user txs but a **natural fit for the bounded
  676-computor tick-signing role** — once the PoW is decoupled, each computor signs each vote once
  (~2.688 M signatures per epoch), well within an XMSS / XMSS^MT key refreshed per epoch.

A realistic sequencing is **A → B → a PQC base**, decided on Qubic's real numbers, and the two layers
(bounded computor/tick vs. unbounded user transactions) may reasonably use different schemes.

## Suggested next steps (low-commitment)

1. Confirm whether QCT already has internal thinking on this.
2. Quantify the exposure precisely — bytes on the wire per tick/tx under each option, spectrum delta, and the
   PoW-redesign constraints.
3. Prototype the **computor-layer stateful-hash-based option** as a contained experiment.

*The author has been contributing post-quantum signature work upstream — an SP 800-208 XMSS/XMSS^MT
implementation submitted to Cloudflare's CIRCL, a verification fuzz harness merged into liboqs, and
hash-based-signature fixes contributed to go-xmssmt / lms-go — alongside fixes across qubic/core and the
surrounding services, and is glad to help drive the quantification and a computor-layer prototype if there
is appetite.*
