# Post-quantum signatures for the Cosmos ecosystem

Research notes by Jay Tseng, 2026-12-09. Prompted by [cosmos/cosmos-sdk#26872](https://github.com/cosmos/cosmos-sdk/pull/26872).

## Summary

* ML-DSA-65 is the safest signature scheme that is standardized today. It is not the most compact.
* FN-DSA (Falcon) is the only near-term scheme with similar verify speed and much smaller keys and signatures. Its standard (FIPS 206) is not final.
* The smaller NIST round 3 candidates (MAYO, SNOVA, UOV, SQIsign) are years from a standard. HAWK was withdrawn after an attack.
* In Cosmos the cost is bytes, not CPU, and it lands on validator commits because CometBFT does not aggregate signatures.
* Aggregating post-quantum signatures needs a proof system. At 100 validators it saves about 1.6x, less than switching to Falcon would.
* Falcon-1024 can be added beside ML-DSA-65 as another key type. The blocker is a stable Go implementation, not the SDK or CometBFT design.
* Recommendation: keep ML-DSA-65 as the default, keep scheme agility, and add FN-DSA once FIPS 206 is final.

## What the PR is

[cosmos/cosmos-sdk#26872](https://github.com/cosmos/cosmos-sdk/pull/26872) (open, by zmanian, closes [cosmos/cosmos-sdk#26871](https://github.com/cosmos/cosmos-sdk/issues/26871)) does not pick a signature scheme. ML-DSA-65 already shipped in v0.55 for validator keys ([cosmos/cosmos-sdk#26436](https://github.com/cosmos/cosmos-sdk/pull/26436)) and account keys ([cosmos/cosmos-sdk#26472](https://github.com/cosmos/cosmos-sdk/pull/26472)).

The PR changes key derivation:

* ML-DSA-65 account keys move to a PQHD (BIP85) path: `m/83696968'/505153'/coin_type'/201'/account'/index'`.
* The scheme ID (`201'`) is part of the path, so post-quantum keys no longer share the secp256k1 BIP44 index space.
* A later scheme becomes a new subtree. FN-DSA IDs are already reserved in the registry.
* It is a CLI-breaking change. Keys created by v0.55 need `--legacy-bip44` to recover.

## ML-DSA-65 today

| | secp256k1 | ed25519 | ML-DSA-65 |
|---|---|---|---|
| Public key (bytes) | 33 | 32 | 1,952 |
| Signature (bytes) | 64 | 64 | 3,309 |
| Default sig-verify gas | 1,000 | 590 | 750 |

Benchmark from this repo (`crypto/keys/*`, Apple M4 Max, `go test -bench`):

| | Sign | Verify |
|---|---|---|
| secp256k1 | 22 µs | 84 µs |
| ML-DSA-65 | 160 µs | 85 µs |

Why it is a reasonable default:

* FIPS 204 has been final since August 2024.
* Signing is integer-only, so it is straightforward to make constant-time in wallets, HSMs and KMS.
* Verify costs the same CPU as secp256k1.
* NIST category 3 gives margin over the category 1 and 2 options.

The cost is size. At the default `TxSizeCostPerByte` of 10, the signature alone adds about 33,000 gas of byte cost per transaction.

## Alternatives

Times are relative to ML-DSA-44 = 1, from Cloudflare's mid-2026 table. That table has no ML-DSA-65 or FN-DSA-1024 row.

NIST level is the security category. Levels 1, 3 and 5 mean at least as hard to break as an AES-128, AES-192 or AES-256 key search. Levels 2 and 4 match a SHA-256 or SHA-384 collision search.

| Scheme | Status | NIST level | Public key (B) | Signature (B) | Verify | Sign |
|---|---|---|---|---|---|---|
| ML-DSA-44 | FIPS 204 | 2 | 1,312 | 2,420 | 1 | 1 |
| ML-DSA-65 | FIPS 204 | 3 | 1,952 | 3,309 | n/a | n/a |
| FN-DSA-512 | FIPS 206 not final | 1 | 897 | 666 | 0.7 | 3 |
| FN-DSA-1024 | FIPS 206 not final | 5 | 1,793 | 1,280 | n/a | n/a |
| MAYO one | NIST round 3 | 1 | 1,420 | 454 | 0.4 | 2.1 |
| SNOVA (24,5,4) | NIST round 3 | 1 | 1,016 | 248 | 1.7 | 1.2 |
| UOV Ip-pkc | NIST round 3 | 1 | 43,576 | 128 | 2 | 0.3 |
| SQIsign I | NIST round 3 | 1 | 65 | 148 | 50 | 300 |
| HAWK-512 | Withdrawn | 1 | 1,024 | 555 | 1.2 | 0.25 |
| SLH-DSA-128s | FIPS 205 | 1 | 32 | 7,856 | 40 | 14,000 |

### FN-DSA (Falcon)

The real candidate. Falcon-512 is about 3.4x smaller than ML-DSA-65 (public key plus signature), and verification is integer-only and faster.

* Signing needs floating-point Gaussian sampling, which is hard to make side-channel safe. Emulated floating point is about 20x slower.
* There is no category 3 parameter set, only 1 and 5.
* NIST's PQC project page (updated 2026-12-09) still lists Falcon as "underway", with no FIPS 206 published.
* Falcon has no workable HD public derivation.
* Blockstream's August 2026 report picks Falcon-1024 if choosing a lattice scheme now.

For a chain, verification is the consensus-critical part and it is integer-only. The signing risk sits with wallets and validator KMS.

Measured on an Apple M4 Max with liboqs 0.17.0 (NEON builds, one core, 3-second runs):

| | Verify | Sign | Key generation |
|---|---|---|---|
| ML-DSA-44 | 17.7 µs | 46.1 µs | 18.9 µs |
| ML-DSA-65 | 29.5 µs | 69.8 µs | 32.1 µs |
| Falcon-512 | 15.6 µs | 98.4 µs | 2.8 ms |
| Falcon-1024 | 29.8 µs | 194.8 µs | 8.8 ms |

* Falcon-1024 verifies as fast as ML-DSA-65, signs 2.8x slower, and generates keys about 275x slower.
* Falcon-512 verifies about 1.9x faster than ML-DSA-65.
* Published Intel numbers agree on verify and put Falcon-1024 signing about 1.5x slower than AVX2 ML-DSA-65.
* The Go ML-DSA-65 code in this repo is 2x to 3x slower than liboqs for the same scheme. The table compares schemes, not what a chain runs today.

### Multivariate (MAYO, SNOVA, UOV)

The best sizes, with verify in the same range as ML-DSA. Round 3 runs about two more years, and the family has a history of breaks. Not ready for consensus-critical use.

### HAWK

It was the ideal fit: Falcon-like sizes and no floating point. The team withdrew it from the NIST process in July 2026 after a key-recovery attack. This is the argument against adopting unstandardized schemes.

### SQIsign

The smallest by far, but verify is about 50x slower than ML-DSA-44.

### Hash-based (SLH-DSA, XMSS)

The most conservative security assumptions. Signatures are large (SLH-DSA) or the scheme is stateful (XMSS). Ethereum's consensus research is going this way, with zkVM aggregation.

## Where the size hurts in Cosmos

Validator commits carry the cost, because CometBFT does not aggregate signatures. Figures from the Cosmos docs, for 100 validators and 6-second blocks:

| | ed25519 | ML-DSA-65 |
|---|---|---|
| Commit signatures per block | ~6 KB | ~331 KB |
| Block data per year | ~56 GB | ~1.8 TB |

* A third-party measurement puts an IBC client update at about 534 KB, 31x the ed25519 size.
* The docs say not to enable ML-DSA consensus keys on IBC chains yet. Hermes and the Solidity light client cannot handle them.
* The node key (p2p identity) stays ed25519, and there is no in-place migration for accounts.
* By arithmetic, Falcon-512 would cut the 100-validator commit to about 67 KB and Falcon-1024 to about 128 KB.

## Aggregating validator signatures

Aggregation is hard, and at Cosmos validator-set sizes it saves little. No standardized post-quantum scheme has BLS-style algebra, so signatures cannot be added together. Every working approach proves "N signatures were verified" inside a SNARK or STARK.

| Route | Reported result | Status |
|---|---|---|
| Hash-based XMSS + zkVM (Ethereum leanVM) | 1,400 signatures: ~204 KiB proof, 0.7 s to prove, 4.7 GiB RAM, ~5 ms to verify | Prototype, parameters not final |
| Falcon + LaBRADOR lattice proof | 10,000 signatures: ~74 KB proof, ~6 s to prove, ~2.7 s to verify | Research |
| pqSTARK (BNB Chain test) | 43:1 compression on validator signatures | Test report, read through press coverage |

### Why it is hard

* **ML-DSA is the worst fit.** The LaBRADOR result does not transfer to ML-DSA, and SHAKE hashing is costly inside a proof circuit. Ethereum is moving validators to hash-based signatures instead of aggregating ML-DSA.
* **Folding did not help.** Folding XMSS verifications needs at least 7.1M constraints per signature and did not beat plain recursion in leanVM.
* **CometBFT votes differ per validator.** Each precommit signs its own timestamp (`CanonicalVote.Timestamp`), so validators do not sign identical bytes and the proof must take every timestamp as input.

### What it would save in Cosmos

* With 100 validators, a raw ML-DSA-65 commit is about 331 KB and a leanVM-style proof is about 204 KiB. The gain is roughly 1.6x.
* A raw Falcon-512 commit (about 67 KB) is smaller than any of these proofs.
* Aggregation pays at Ethereum scale, where about 900,000 validators would produce about 90 MB of ML-DSA-65 signatures per slot.

### Drawbacks

* **Prover on the consensus path:** someone must build the proof every block. Proving takes 0.7 to 6 s and several GiB of RAM, which does not fit short block times.
* **New trust assumption:** a soundness bug in the proof system forges a whole quorum, not one signature. LaBRADOR's security proofs rely on rewinding, whose post-quantum standing is unclear.
* **Gossip is not reduced:** individual votes still travel the network at full size. Only the stored commit and light-client data shrink.
* **Stateful keys:** XMSS keys are one-time per slot and reuse breaks them, a risk for validator failover and HSMs.
* **Accountability:** the proof needs a signer bitmap, and double-sign evidence still needs the raw signatures.
* **Ecosystem cost:** every IBC light client and relayer needs a new verifier.
* **Account signatures are untouched:** BNB's test still lost about 40% of native transfer TPS (4,973 to 2,997) with ML-DSA-44 transaction signatures.

## Adding Falcon-1024 beside ML-DSA-65

It is possible. ML-DSA-65 is already a key type in SDK v0.55 and CometBFT v0.40.0, and Falcon-1024 would follow the same pattern. What is missing is a stable Go implementation.

### What it takes

| Layer | Changes |
|---|---|
| CometBFT | New `crypto/falcon1024` package, field 6 in the `PublicKey` oneof (`keys.proto`), `crypto/encoding/codec.go`, a registry entry in `types/params.go`, e2e wiring |
| SDK | New `crypto/keys/falcon1024` package and proto, codec registration (amino, proto, CometBFT conversion, multisig), a `SigVerifyCostFalcon1024` auth param with a case in `x/auth/ante/sigverify.go`, keyring and HD algo, genutil, testnet and PoA wiring |

* **Size limits need no change.** `MaxSignatureSize` is the largest across schemes, already 3,309 B for ML-DSA-65. The commit and remote-signer limits derive from it.
* **Both schemes can coexist.** `ValidatorParams.PubKeyTypes` is a list, so a chain can allow both key types.
* **Accounts need only the SDK.** Validator keys need both repos.
* **Gas:** verify CPU matches ML-DSA-65, so a similar verify cost fits. The byte cost drops with the signature size.

### Blockers

* **No library in the current dependencies.** circl v1.6.3, which CometBFT uses for ML-DSA, and the Go 1.27 standard library have no Falcon.
* **The one full Go implementation is unstable.** `pornin/go-fn-dsa` states it is not the final FN-DSA and will break compatibility until v1.0, after the standard. It has no releases and mentions no audit. `Indra4091/falconGo` is verify-only and was last published in February 2024.
* **cgo is the alternative.** Wrapping a C library puts C code on the consensus path.
* **The standard is not final.** If FIPS 206 changes an encoding, a library upgrade becomes consensus-breaking.

### Risks to design for

* **Pre-standard naming:** name and version the key type as pre-standard and pin the implementation, so the final FN-DSA can be a separate type.
* **Malleability:** accept only the fixed-size 1,280 B encoding and reject non-canonical signatures. The transaction hash covers the signature bytes.
* **Signing:** floating-point signing is a side-channel risk. `go-fn-dsa` with emulated floating point signs about 8x slower.
* **Signers:** remote signers, HSMs and hardware wallets each need Falcon support.
* **Ecosystem:** IBC counterparties, relayers and wallets must support the new key type, as with ML-DSA-65.
* **Key derivation:** seed-to-key derivation is stable only once the standard fixes key generation. The PQHD registry already reserves FN-DSA scheme IDs.

### Payoff

A 100-validator commit drops from about 331 KB to about 128 KB (2.6x) at the same verify CPU.

## What other chains do

| Chain | Scheme | Status |
|---|---|---|
| Algorand | Falcon-1024 | Accounts live on mainnet since August 2026 (v5.0.0); consensus still Ed25519 |
| NEAR | ML-DSA-65 | Live on mainnet since July 20, 2026 (release 2.13) |
| QRL | XMSS (hash-based) | Live since 2018; QRL 2.0 adds ML-DSA, not yet on mainnet |
| Sui | ML-DSA-65 for accounts, SLH-DSA-128s for vaults | Testnet since November 26, 2026; mainnet targeted Q1 2027 |
| Aptos | SLH-DSA-SHA2-128s (AIP-137) | Accepted, devnet only, opt-in |
| Solana | Falcon | Anza and Firedancer both picked it; mainnet asset protection targeted by March 31, 2027 |
| BNB Chain | ML-DSA-44 for transactions, pqSTARK for vote aggregation | Migration report May 2026, testnet tooling |
| Tron | Not stated in the sources found | On Nile testnet |
| Ethereum | Any scheme for accounts; hash-based leanXMSS for consensus | EIP-8141 scheduled for the Hegotá fork (2027); target reportedly moved up to end of 2027 |
| Bitcoin | Undecided | BIP-360 is a draft that hides public keys but adds no post-quantum signature |
| Polkadot | Hash-based first, then hybrid Falcon | Open proposal |
| Hedera | Not stated | Node communications first, user keys in 2027 |
| Avalanche, Cardano | Not chosen | Working group and evaluation only |

Patterns:

* **ML-DSA camp:** Cosmos, NEAR, Sui (ML-DSA-65), BNB Chain (ML-DSA-44).
* **Falcon camp:** Algorand, Solana, Polkadot. They accept the unfinished standard for smaller signatures.
* **Hash-based camp:** Ethereum consensus, Aptos, QRL, Sui vaults.
* **Account migration:** NEAR and Algorand let an existing account switch to a post-quantum key without changing its address. Cosmos has no in-place account migration.
* **Consensus aggregation:** Ethereum and BNB Chain plan to aggregate post-quantum validator signatures with a zkVM or STARK. CometBFT has none.
* **Solana today:** the only live option is the Winternitz Vault, a hash-based program that needs no protocol change. The Falcon syscall proposal (SIMD-0461) was closed unmerged in June 2026.
* **Ethereum accounts:** EIP-8141 ships no cryptography. It lets each account verify whatever scheme it chooses. The ML-DSA and Falcon precompile proposals (EIP-8051, EIP-8052) were still drafts in the sources found.

## Recommendation

* Keep ML-DSA-65 as the default. It is the only finalized lattice scheme with simple constant-time signing.
* Treat scheme agility as the real requirement. The PQHD derivation in the PR provides it for accounts.
* Add FN-DSA as a second key type once FIPS 206 is final, starting with validator consensus keys where the byte cost multiplies.
* Before that, offer Falcon-1024 only as an opt-in, experimental key type with a versioned name.
* Skip ML-DSA-44. It saves only 29% and drops to category 2.
* Do not build consensus signature aggregation now. A smaller signature is the cheaper lever at Cosmos validator-set sizes. Revisit once Ethereum's lean consensus ships.
* Watch the gap other chains are closing on accounts: in-place key migration.

## Caveats

* Relative timings come from Cloudflare's table and are rough. The absolute numbers are from one machine.
* FIPS 206 status: secondary sources disagree on whether a public draft exists. NIST's own page lists no publication.
* The chain survey relies mostly on crypto news coverage, not project specs. Treat dates as targets that may slip.
* The liboqs Falcon build signs with hardware floating point. A side-channel-safe build with emulated floating point would sign slower than measured.
* The Falcon commit sizes are arithmetic (validators x signature size), not measurements.
* Aggregation figures come from repository READMEs, one paper, and press coverage of BNB's report. None is an audited benchmark, and the leanVM numbers vary between repository copies.
* The accountability and stateful-key drawbacks are reasoning from how the schemes work. No source found covers slashing with aggregated proofs.
* The Falcon-1024 change list comes from reading the ML-DSA-65 code paths in the SDK and CometBFT v0.40.0. Nothing was built or tested, and mixed validator sets were not traced past param validation.
* The Falcon-1024 design risks are reasoning, not sourced. Which signers and hardware wallets already support Falcon was not checked.

## Sources

* [cosmos/cosmos-sdk#26872](https://github.com/cosmos/cosmos-sdk/pull/26872) and [cosmos/cosmos-sdk#26871](https://github.com/cosmos/cosmos-sdk/issues/26871)
* [Cosmos docs: Post-quantum keys](https://docs.cosmos.network/sdk/latest/keys/post-quantum-keys)
* [Cosmos blog: Post-Quantum Ledger Security 2026.1](https://cosmos.network/blog/post-quantum-ledger-security-20261)
* [Tsotchke: pq-consensus-bandwidth](https://github.com/Tsotchke-Corporation/pq-consensus-bandwidth)
* [Cloudflare: ML-DSA will have to do](https://blog.cloudflare.com/ml-dsa-will-have-to-do/)
* [Cloudflare: A look at the latest post-quantum signature candidates](https://blog.cloudflare.com/another-look-at-pq-signatures/)
* [Blockstream: lattice signatures for Bitcoin](https://blog.blockstream.com/lattice-signatures-for-bitcoin/)
* [NIST: round 3 additional signatures](https://csrc.nist.gov/projects/pqc-dig-sig/round-3-additional-signatures)
* [NIST: Post-Quantum Cryptography project](https://csrc.nist.gov/projects/post-quantum-cryptography)
* [The Qubit Report: HAWK withdrawn](https://thequbitreport.com/security-policy/2026/08/13/hawk-lattice-signature-scheme-withdrawn-from-nist-round-3-after-ai-assisted-key-recovery-attack/)
* [Algorand: post-quantum track record](https://algorand.co/technology/post-quantum)
* [TokenPost: Algorand 2.7 million post-quantum transactions](https://www.tokenpost.com/news/technology/34563)
* [Crypto Briefing: NEAR post-quantum key support](https://cryptobriefing.com/near-protocol-post-quantum-key-support/)
* [Crypto Briefing: Sui quantum-safe roadmap](https://cryptobriefing.com/sui-quantum-safe-post-quantum-signatures/)
* [TokenPost: Sui post-quantum signatures on Devnet](https://www.tokenpost.com/news/technology/31418)
* [Crypto Briefing: Aptos AIP-137](https://cryptobriefing.com/aptos-aip-137-post-quantum-signatures/)
* [Anza: Securing Solana against a quantum adversary](https://www.anza.xyz/blog/securing-solana-against-a-powerful-quantum-adversary)
* [Jump Crypto: Quantum migration paths for Solana](https://jumpcrypto.com/resources/quantum-migration-paths-for-solana)
* [SIMD-0461 pull request](https://github.com/solana-foundation/solana-improvement-documents/pull/461)
* [The Block: major blockchains advance post-quantum roadmaps](https://www.theblock.co/news/ecosystems/2026-12-03-solana-ethereum-major-blockchains-advance-post-quantum-roadmaps-fresh-cryptography-scares-449707)
* [EIP-8141 post-quantum roadmap](https://eip8141.io/pq-roadmap)
* [ethresear.ch: lattice or hash-based](https://ethresear.ch/t/post-quantum-lattice-or-hash-based-one-question-two-right-answers/26003)
* [shattered.io: Bitcoin quantum risk and BIP-360](https://shattered.io/bitcoin-quantum-risk-bip-360-2026/)
* [DAIC: which blockchains are ready for Q-Day](https://daic.capital/blog/quantum-resistant-crypto-protocols)
* [open-quantum-safe/liboqs](https://github.com/open-quantum-safe/liboqs) (0.17.0, `tests/speed_sig`)
* [Falcon: performance](https://falcon-sign.info/)
* [CRYSTALS-Dilithium: performance](https://pq-crystals.org/dilithium/)
* [leanEthereum/leanVM](https://github.com/leanEthereum/leanVM)
* [Lean Consensus: 2026 Plan](https://hackmd.io/@tcoratger/ryS1ElrWbx)
* [ethresear.ch: folding vs full-verifier recursion in leanVM](https://ethresear.ch/t/folding-vs-full-verifier-recursion-for-pq-signature-aggregation-in-leanvm-measurements-and-negative-results/26227)
* [Aggregating Falcon Signatures with LaBRADOR](https://eprint.iacr.org/2024/311.pdf)
* [a16z crypto: lattice SNARK aggregation](https://a16zcrypto.com/posts/article/fast-post-quantum-signature-aggregation-with-lattice-snarks)
* [Stellar discussion #1830: Falcon and LaBRADOR](https://github.com/orgs/stellar/discussions/1830)
* [SoK: Post-Quantum Multi-Party Signature Aggregation](https://eprint.iacr.org/2026/2222.pdf)
* [GOAT research: survey of Ethereum's post-quantum consensus](https://hackmd.io/@goatresearch/H1G2tOCwGx)
* [Domain Specific Post Quantum Signatures for Blockchains](https://arxiv.org/pdf/2609.24689)
* [BNB Chain: BSC post-quantum migration report](https://www.bnbchain.org/en/blog/bsc-post-quantum-cryptography-migration-report)
* [Blockonomi: BSC test cuts throughput by 40%](https://blockonomi.com/bnb-smart-chains-post-quantum-cryptography-test-cuts-throughput-by-40/)
* [pornin/go-fn-dsa](https://github.com/pornin/go-fn-dsa)
* [Indra4091/falconGo](https://github.com/Indra4091/falconGo)
