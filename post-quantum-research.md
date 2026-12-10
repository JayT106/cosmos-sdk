# Post-quantum signatures for the Cosmos ecosystem

Research notes by Jay Tseng, 2026-12-09. Prompted by [cosmos/cosmos-sdk#26872](https://github.com/cosmos/cosmos-sdk/pull/26872).

## TL;DR

* **Scheme:** keep ML-DSA-65 as the default. Add Falcon (FN-DSA) as a second key type once FIPS 206 is final.
* **Cost:** the problem is bytes, not CPU. A 100-validator commit grows from 10.6 KB to 335 KB per block.
* **Aggregation:** not worth building now. At 100 validators the best proof saves 1.5x, less than Falcon would.
* **Cheap wins:** store each commit once (3x), trim IBC updates (3.3x), and prune old signatures (137x on stored commits).
* **Checkpoints:** an ML-DSA checkpoint every 100 blocks cuts commit bytes per block 26x. Safety between checkpoints is classical, and the prototype has open gaps.

## Summary

* ML-DSA-65 is the most practical signature scheme standardized today. It is not the most compact.
* FN-DSA (Falcon) is the only near-term scheme with similar verify speed and much smaller keys and signatures. Its standard (FIPS 206) is not final.
* The smaller NIST round 3 candidates (MAYO, SNOVA, UOV, SQIsign) are years from a standard. HAWK was withdrawn after an attack.
* In Cosmos the cost is bytes, not CPU, and it lands on validator commits because CometBFT does not aggregate signatures.
* Aggregating post-quantum signatures needs a proof system. At 100 validators the smallest general proof (97-bit conjectured security) saves at most 1.5x, less than switching to Falcon would.
* Stored commit history can shrink about 137x: keep one copy of each commit (3x) and prune signatures between kept commits.
* A post-quantum checkpoint every 100 blocks over a classical commit cuts the commit bytes in each block 26x. Between checkpoints, safety is classical.
* Falcon-1024 can be added beside ML-DSA-65 as another key type. The blocker is a stable Go implementation, not the SDK or CometBFT design.
* Recommendation: keep ML-DSA-65 as the default, keep scheme agility, and add FN-DSA once FIPS 206 is final.

## What the PR is

[cosmos/cosmos-sdk#26872](https://github.com/cosmos/cosmos-sdk/pull/26872) (open with changes requested, marked experimental, by zmanian, closes [cosmos/cosmos-sdk#26871](https://github.com/cosmos/cosmos-sdk/issues/26871)) does not pick a signature scheme. ML-DSA-65 already shipped in v0.55 for validator keys ([cosmos/cosmos-sdk#26436](https://github.com/cosmos/cosmos-sdk/pull/26436)) and account keys ([cosmos/cosmos-sdk#26472](https://github.com/cosmos/cosmos-sdk/pull/26472)).

The PR changes key derivation:

* `keys add --key-type ml_dsa_65` derives on a PQHD (BIP85) path by default: `m/83696968'/505153'/coin_type'/201'/account'/index'`. `hd.MlDsa65` in Go stays on BIP44.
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
| ML-DSA-65 | about 300 µs (150 to 750 µs, key-dependent) | 85 µs |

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
| HAWK-512 | Withdrawn | 1 claimed | 1,024 | 555 | 1.2 | 0.25 |
| SLH-DSA-128s | FIPS 205 | 1 | 32 | 7,856 | 40 | 14,000 |

### FN-DSA (Falcon)

The real candidate. Falcon-512 is about 3.4x smaller than ML-DSA-65 (public key plus signature), and verification is integer-only and faster.

* Signing needs floating-point Gaussian sampling, which is hard to make side-channel safe. Emulated floating point is about 20x slower.
* NIST's September 2026 plan has draft FIPS 206 specify fixed-point arithmetic for key generation and signing, so FN-DSA will differ from today's Falcon.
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
* The Go ML-DSA-65 code in this repo is about 3x slower to verify and roughly 4x slower to sign than liboqs for the same scheme. The table compares schemes, not what a chain runs today.

### Multivariate (MAYO, SNOVA, UOV)

The best sizes, with verify in the same range as ML-DSA. Round 3 runs about two more years, and the family has a history of breaks. Not ready for consensus-critical use.

### HAWK

It was the ideal fit: Falcon-like sizes and no floating point. The team withdrew it from the NIST process in July 2026 after a key-recovery attack cut its estimated security from about 2^150 to 2^108. This is the argument against adopting unstandardized schemes.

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

* A third-party measurement puts an IBC client update at about 534 KB, 31x the ed25519 size. It counts one validator set. An update carries two and measures 738 KB (30x).
* The docs say not to enable ML-DSA consensus keys on IBC chains yet. Hermes and the Solidity light client cannot handle them.
* The node key (p2p identity) stays ed25519, and there is no in-place migration for accounts.
* By arithmetic, Falcon-512 would cut the 100-validator commit to about 67 KB and Falcon-1024 to about 128 KB.

## Aggregating validator signatures

Aggregation is hard, and at Cosmos validator-set sizes it saves little. No standardized post-quantum scheme has BLS-style algebra, so signatures cannot be added together. Every measured approach proves "N signatures were verified" inside a proof system.

| Route | Reported result | Status |
|---|---|---|
| Hash-based XMSS + zkVM (Ethereum leanVM) | 1,300 signatures: 204 KiB proof, 0.4 s to prove, 2.7 GiB RAM, ~5 ms to verify | Prototype, 62-bit quantum soundness, parameters not final |
| Falcon-512 + LaBRADOR lattice proof | 10,000 signatures: 74 KB for the proof alone, 6 s to prove and 2.7 s to verify on one thread | Research |
| Falcon-512 + Aerie | 32,768 signatures: 42.1 B per signature with salts, 0.65 s to prove | Preprint, 2026, classical security proof |
| ML-DSA + lattice commitment (Akita) | 32,768 ML-DSA-44 signatures: 49.2 B each, 2.7 s on 16 cores. ML-DSA-87: 82.7 B each, 4.1 s | Preprint, 2026, classical security proof |
| ML-DSA-87 + hash-based proof (Geode) | 65,536 signatures: 127 B each (8.3 MB in total), 11 to 52 minutes to prove, depending on the prover | Preprint, 2026, not independently reviewed |
| ML-DSA-87 in a general zkVM | One signature: 9.4 MB proof in 21 minutes (RISC Zero), 96 MB in 4.5 minutes (SP1) | Forum benchmark, proof mode and hardware not stated |
| General zkVM, final compressed proof | 218 KiB (RISC Zero, 97-bit conjectured), 533 KiB (Stwo, 96-bit conjectured), 1.21 MiB (SP1, 100-bit proven; its 870 KiB shrink proof is not returned by the API) | Measured, excluding public inputs |
| pqSTARK (BNB Chain test) | Six ML-DSA-44 signatures: 14.5 KB to about 340 B (43:1) | Test report, no prover or security detail |

### Why it is hard

* **ML-DSA is hard to aggregate.** SHAKE hashing is costly inside a proof. Two 2026 preprints aggregate ML-DSA signatures; their headline figures are for 32,768 signatures or more. Ethereum is moving validators to hash-based signatures instead.
* **Folding did not help.** Folding XMSS verifications needs at least 7.1M constraints per signature and did not beat plain recursion in leanVM.
* **CometBFT votes differ per validator.** Each precommit signs its own timestamp (`CanonicalVote.Timestamp`), so validators do not sign identical bytes and the proof must take every timestamp as input.

### What it would save in Cosmos

* A general zkVM proof is 218 KiB to 1.21 MiB before public inputs. It must replace 68 to 384 ML-DSA-65 signatures just to break even.
* With 100 validators the signatures total 331 KB, so the smallest proof (218 KiB, 97-bit conjectured security) saves 1.5x and the others are larger than the commit.
* Proving one ML-DSA-87 signature in a general zkVM took 4.5 to 21 minutes on unstated hardware. At that rate it does not fit a 6-second block.
* The dedicated ML-DSA aggregators reach 49 to 127 B per signature at 32,768 signatures or more. No measured ML-DSA-65 figure was found. BNB's report claims six ML-DSA-44 signatures shrink to about 340 B but gives no prover or security detail.
* A raw Falcon-512 commit (about 67 KB) is smaller than any general zkVM proof.
* Aggregation pays at Ethereum scale, where about 28,000 of roughly 900,000 validators vote per slot, about 90 MB of ML-DSA-65 signatures.

### Drawbacks

* **Prover on the consensus path:** someone must build the proof every block. Dedicated provers take 0.4 to 6 s (RAM is reported only for leanVM, 2.7 GiB). A general zkVM took minutes for one ML-DSA signature.
* **New trust assumption:** a soundness bug in the proof system forges a whole quorum, not one signature. LaBRADOR's security proofs rely on rewinding, whose post-quantum standing is unclear.
* **Gossip is not reduced:** individual votes still travel the network at full size. Only the stored commit and light-client data shrink.
* **Stateful keys:** XMSS keys are one-time per slot and reuse breaks them, a risk for validator failover and HSMs.
* **Accountability:** the proof needs a signer bitmap, and double-sign evidence still needs the raw signatures.
* **Ecosystem cost:** every IBC light client and relayer needs a new verifier.
* **Account signatures are untouched:** BNB's test still lost about 40% of native transfer TPS (4,973 to 2,997) with ML-DSA-44 transaction signatures.

## Reducing the size impact

The target was 100x fewer post-quantum bytes. Stored commit history can get there. Commit bytes in each block reach about 26x, and only by not signing every block with ML-DSA. If every validator signs every block with a post-quantum key, the best available is Falcon-512, about 5x.

### Measured sizes

Encoded with CometBFT v0.40.0 and generated keys. 100 validators unless stated.

| | ed25519 | ML-DSA-65 |
|---|---|---|
| Commit | 10.6 KB | 335 KB |
| Commit trimmed to 67 signatures | 7.7 KB | 225 KB |
| Commit with signatures removed (flag, address and timestamp kept) | 4.0 KB | 4.0 KB |
| Validator set | 6.9 KB | 201 KB |
| IBC update (commit, two validator sets) | 24.8 KB | 738 KB |
| Light-client attack evidence, all validators signing | about 24 KB | 735 KB |
| Same evidence, 180 validators | about 44 KB | 1.32 MB |

### Where the bytes go

* **Storage:** a node stores each commit three times: inside the next block, as the block commit, and as the seen commit. With ML-DSA-65 that is about 1.0 MB per block, or 5.3 TB a year at 6-second blocks.
* **Wire:** each validator sends a prevote and a precommit per height. The precommits travel again inside the next block.
* **IBC:** every client update carries the commit and two full validator sets.
* **Transaction index:** it stores the full transaction bytes a second time.

### Options

| Step | Change | Scope | Gain at 100 validators |
|---|---|---|---|
| 1 | Store each commit once | Node-local | 3x on commit storage |
| 1 | Relayer trims the commit to the smallest two-thirds subset, and the client keeps the validator set | Relayer, then ibc-go | 3.3x per IBC update (738 to 226 KB) |
| 1 | Send the last commit as short IDs and fetch on a miss | P2P, opt-in | About 1.5x on the wire (estimate) |
| 2 | Prune commit signatures between kept commits and keep the signer record (flag, address, timestamp) | New blocksync mode | 137x on commit storage including step 1 (about 46x on its own), keeping every 100th commit |
| 3 | Post-quantum checkpoint every N blocks over an ed25519 commit per block | App level, with vote extensions | 26x on commit bytes in each block at N = 100, capped at 32x |
| 4 | Aggregated classical commit (BLS) with post-quantum checkpoints | Large CometBFT change | About 138x on commit bytes per block (estimate) |

* **Step 2:** storage falls from 1.0 MB to 7.3 KB per block, about 38 GB a year. An ed25519 chain stores 167 GB a year today. The signer record (flag, address, timestamp) stays because slashing and reward replay need it. A syncing node follows the hash chain back from a kept commit.
* **Steps 2 and 3 together:** signatures behind the last checkpoint can be pruned. History then costs 6.2 KB per block, 162x less than the 1.0 MB of three ML-DSA-65 copies.
* **Step 3 and old chains:** the ed25519 commit stays in every block, so IBC counterparties that have not upgraded keep working.
* **Step 4:** the BLS commit size (about 0.2 KB) is an estimate. It needs every validator to sign the same bytes, which v0.40.0 votes do not.

### Post-quantum checkpoints

Tested with a prototype app on CometBFT v0.40.0: four validators, ML-DSA-65 keys, a checkpoint every 5 blocks.

* Validators keep their ed25519 consensus keys and register an ML-DSA-65 key in an app module.
* Every Nth block is a checkpoint height. Once that block is final, each validator signs its hash with ML-DSA in the vote extension of the next block.
* The following proposer packs signatures from more than two thirds of the voting power into one checkpoint transaction.
* The prototype checks it in `ProcessProposal`: registered keys, no repeated signer, more than two thirds of the power, the right chain and height, and the same hash the node finalized itself.
* That check is not enough once classical keys break. A forged classical commit can land a block that honest apps rejected. A real design must verify the checkpoint where it is recorded (`FinalizeBlock`, treating an invalid one as a no-op), and clients must verify the ML-DSA signatures, never only inclusion.
* In the prototype every checkpoint landed two blocks after its height, matching the block hash on each of the four nodes. Nine kinds of bad checkpoint were rejected.

Rules the design depends on:

* **Sign only final blocks.** Babylon's BLS checkpoints sign the block being voted on. That fails when the checkpoint must outlive broken consensus keys. CometBFT lets a validator precommit a second block in a later round once it sees two thirds of the prevotes for it, and broken keys can forge those prevotes. A test reproduced the mechanic: one honest validator, signing in-flight, produced valid ML-DSA signatures over two blocks at one height through a normal relock.
* **Sign once, on one chain.** A validator signs one hash per checkpoint height and must persist that record, like the double-sign guard on its consensus key. It must also sign only chains that contain every hash it signed before. Rolling back past a signed checkpoint and signing the other fork is equivocation, even with no double sign at one height. Two conflicting checkpoints then need one third of the post-quantum power to break a rule, which can be proven and slashed.
* **Empty extensions stay valid.** A validator with nothing to sign still votes, so a missing checkpoint signature cannot stop blocks. A non-empty invalid extension gets the whole precommit rejected. Precommits that arrive after the commit skip `VerifyVoteExtension`, so the proposer must re-check each signature, as the prototype does.
* **Retry.** If a checkpoint does not land, validators sign the same hash again in later blocks. The prototype stops retrying a height once the next checkpoint height is reached.

The trade-off:

* **Between checkpoints, safety is classical.** Validator keys live for years. An attacker with a quantum computer breaks them offline, then signs as the validators.
* **The damage is bounded, but recovery is manual.** That attacker can fork or stall the newest blocks, and can stall checkpoints by splitting honest validators across forks. At most one fork can get a checkpoint; none may. Recovery can exceed N blocks, because a fork can start just after the last checkpoint and resolve only when the next one lands. CometBFT's rollback command undoes one height at a time.
* **Who is protected:** history, light clients and IBC clients that follow checkpoints. A user who needs post-quantum finality waits for the next checkpoint.
* **N is a governance setting.** N = 1 is ML-DSA on every block, at full cost.
* **Prior art:** Algorand's state proofs are similar: Falcon signatures every 256 rounds over classical consensus, for light clients, with a 30% weight threshold.

Cost per block at 100 validators and N = 100:

| | Bytes per block |
|---|---|
| ML-DSA-65 commit every block | 335 KB |
| ed25519 commit | 10.6 KB |
| Checkpoint transaction (67 signatures, 223 KB) spread over 100 blocks | 2.2 KB |
| Total in the block | 12.8 KB, 26x smaller |
| Extended commit each node stores for vote extensions | 17.3 KB, and 349 KB at a checkpoint |

* **Vote extensions are not free.** Once enabled, every precommit carries a 64-byte extension signature, and CometBFT stores an extended commit per height until pruning passes the evidence window. Counting stored bytes (three commit copies plus the extended commit), the gain falls from 26x to about 18x.
* **Alternative:** send checkpoint signatures as ordinary transactions. That avoids the extended commit but depends on the mempool. Not tested.

### Transactions

* **Session keys:** one ML-DSA signature authorizes a short-lived classical key. At 100 transactions per session that is about 34x (8.4x at 10 transactions, ceiling 51.7x), with the same classical window as checkpoints.
* **Proof aggregation:** the measured results are 36x to 56x on ML-DSA-44 and ML-DSA-87 signatures, at 32,768 signatures or more. No ML-DSA-65 figure was found. None reaches 100x.
* **Falcon-512:** a flat 5x. Aggregated with Aerie it is 42 B per signature at 32,768 signatures, 16x smaller than raw Falcon-512.

### Limits to design for

* **Evidence size.** Light-client attack evidence carries a commit, a validator set and the list of byzantine validators. The evidence and peer message limits are 1 MiB, and the RPC body limit is 1 MB. The table shows the worst case, where every validator signs and is byzantine. With ML-DSA-65 at 100 validators that is over the RPC limit as JSON, the path light clients use to report it. With 67 signers and 34 byzantine validators it is 494 KB. From about 143 validators, with all of them signing, it is over the 1 MiB limits. In tests a node accepted such evidence locally, but it was never proposed in a block and never reached a peer. Evidence needs the same trimming as commits, or limits that scale with the key type.
* **Forged slashing.** Once classical keys break, an attacker can forge fresh double-sign evidence and get honest validators slashed and tombstoned. A short evidence window does not prevent it. The checkpoint quorum should be measured against the validator set fixed at the previous checkpoint, and classical-key evidence should not change that set. This is reasoning, not tested.
* **Pruning.** Signature pruning must stay behind the evidence window and the last verified checkpoint.
* **Compact relay.** A validator can send different valid signature bytes to different peers and force fallback fetches. The worst case is today's size plus the short IDs and one extra round trip.
* **Small blocks.** CometBFT panics when `Block.MaxBytes` cannot hold the header, commit and evidence reserve. v0.40.0 reserves about 336 KB for the commit at 100 validators whatever the key type.

### Rejected

* **Classical prevotes with post-quantum precommits:** forged prevotes can unlock validators after a commit.
* **Hash-based stateful signatures:** they can be smaller (Blockstream's SHRINCS reports 324 B), but the signer must keep state and a key signs few times.
* **Signing committees:** they weaken the two-thirds threshold.

### Order of work

* Step 1 first. Nothing in it breaks consensus.
* Step 2 next, for full and archive nodes.
* Step 3 only if a classical window of N blocks is acceptable.
* Step 4 and proof aggregation stay research.

## Adding Falcon-1024 beside ML-DSA-65

It is possible. ML-DSA-65 is already a key type in SDK v0.55 and CometBFT v0.40.0, and Falcon-1024 would follow the same pattern. What is missing is a stable Go implementation.

### What it takes

| Layer | Changes |
|---|---|
| CometBFT | New `crypto/falcon1024` package, field 6 in the `PublicKey` oneof (`keys.proto`), `crypto/encoding/codec.go`, a registry entry in `types/params.go`, e2e wiring |
| SDK | New `crypto/keys/falcon1024` package and proto, codec registration (amino, proto, CometBFT conversion, multisig), a `SigVerifyCostFalcon1024` auth param with a case in `x/auth/ante/sigverify.go`, an x/auth params migration with a consensus version bump, keyring and HD algo, genutil, testnet and PoA wiring |

* **Size limits need no change.** `MaxSignatureSize` is the largest across schemes, already 3,309 B for ML-DSA-65. The commit and remote-signer limits derive from it.
* **Both schemes can coexist.** `ValidatorParams.PubKeyTypes` is a list, so a chain can allow both key types.
* **Accounts need only the SDK if it imports the Falcon library directly.** The ML-DSA-65 account key wraps CometBFT's package. Validator keys need both repos.
* **Gas:** in liboqs, verify time matches ML-DSA-65. Benchmark the Go implementation before setting the cost. The byte cost drops with the signature size.

### Blockers

* **No library in the current dependencies.** circl v1.6.3, which CometBFT uses for ML-DSA, and the Go 1.27 standard library have no Falcon.
* **The one full Go implementation is unstable.** `pornin/go-fn-dsa` states it is not the final FN-DSA and will break compatibility until v1.0, after the standard. Its only versions are pre-1.0 tags (latest v0.3.0), and it mentions no audit. `Indra4091/falconGo` is verify-only and was last published in February 2024.
* **cgo is the alternative.** Wrapping a C library puts C code on the consensus path.
* **The standard is not final.** If FIPS 206 changes an encoding, a library upgrade becomes consensus-breaking. NIST's September 2026 plan already moves key generation and signing to fixed-point arithmetic.

### Risks to design for

* **Pre-standard naming:** name and version the key type as pre-standard and pin the implementation, so the final FN-DSA can be a separate type.
* **Malleability:** accept only the fixed-size 1,280 B encoding and reject non-canonical signatures. The transaction hash covers the signature bytes.
* **Signing:** floating-point signing is a side-channel risk. `go-fn-dsa` with emulated floating point signs about 8x slower.
* **Signers:** remote signers, HSMs and hardware wallets each need Falcon support.
* **Ecosystem:** IBC counterparties, relayers and wallets must support the new key type, as with ML-DSA-65.
* **Key derivation:** seed-to-key derivation is stable only once the standard fixes key generation. The PQHD registry already reserves FN-DSA scheme IDs.

### Payoff

A 100-validator commit drops from about 331 KB to about 128 KB (2.6x) at similar verify CPU in liboqs.

## What other chains do

| Chain | Scheme | Status |
|---|---|---|
| Algorand | Falcon-1024 | Accounts live on mainnet since August 2026 (v5.0.0); consensus still Ed25519 |
| NEAR | ML-DSA-65 | Live on mainnet since July 20, 2026 (release 2.13) |
| QRL | XMSS (hash-based) | Live since 2018; QRL 2.0 adds ML-DSA, not yet on mainnet |
| Sui | ML-DSA-65 for accounts, SLH-DSA-128s for vaults | Testnet since November 26, 2026; mainnet targeted Q1 2027 |
| Aptos | SLH-DSA-SHA2-128s (AIP-137) | Accepted, devnet only, opt-in |
| Solana | Falcon-512 leading candidate, not committed; recovery keys under Falcon-512, ML-DSA-44 and SLH-DSA-128s | Planned: asset protection by March 31, 2027; hash-based consensus by end of 2027 |
| BNB Chain | ML-DSA-44 for transactions, pqSTARK for vote aggregation | Test report May 2026; BEP-713 roadmap (December 3, 2026) targets testnet verification tools by January 2027, no mainnet date |
| Tron | FN-DSA-512 (Falcon) and ML-DSA-44 | On Nile testnet since June 30, 2026; each scheme needs its own governance vote |
| Ethereum | Any scheme for accounts; hash-based leanXMSS for consensus | EIP-8141 (draft) scheduled for the Hegotá fork; the Ethereum Foundation targets December 2029; an Ethlabs proposal for 2027 (pqai27) is not adopted |
| Bitcoin | Undecided | BIP-360 is a draft that hides public keys but adds no post-quantum signature |
| Polkadot | Hash-based (SLH-DSA) first, then hybrid Falcon | Draft RFC |
| Hedera | FN-DSA (Falcon) once FIPS 206 is final | Planned: node TLS first, then hybrid Ed25519 + FN-DSA event signing, then a user key type |
| Avalanche | ML-DSA prototype for EVM signature verification | Prototype and proposal, December 2026 |
| Cardano | Not chosen; a draft proposes ML-DSA-44 | Roadmap published December 3, 2026 |

Patterns:

* **ML-DSA camp:** Cosmos, NEAR, Sui (ML-DSA-65), BNB Chain (ML-DSA-44), Avalanche (prototype).
* **Falcon camp:** Algorand ships Falcon before the standard is final, and Tron's testnet build carries it beside ML-DSA-44. Hedera plans it once FIPS 206 is final. Polkadot's draft adds it after a hash-based first step. Solana leans to Falcon-512 but has not committed.
* **Hash-based camp:** Ethereum consensus, Solana consensus (planned), Aptos, QRL, Sui vaults.
* **Account migration:** NEAR and Algorand let an existing account switch to a post-quantum key without changing its address. Cosmos has no in-place account migration.
* **Consensus aggregation:** Ethereum and BNB Chain plan to aggregate post-quantum validator signatures with a zkVM or STARK. CometBFT has none.
* **Solana today:** the only live option is the Winternitz Vault, a hash-based program that needs no protocol change. The Falcon syscall proposal (SIMD-0461) was closed unmerged in June 2026.
* **Ethereum accounts:** EIP-8141 ships no cryptography. It lets each account verify whatever scheme it chooses. The ML-DSA and Falcon precompile proposals (EIP-8051, EIP-8052) are still in research, and an ML-DSA precompile proposal (EIP-8355) was declined for Hegotá.

## Recommendation

* Keep ML-DSA-65 as the default. ML-DSA is the only finalized lattice signature standard, and its signing uses integers only.
* Treat scheme agility as the real requirement. The PQHD derivation in the PR provides it for accounts.
* Add FN-DSA as a second key type once FIPS 206 is final, starting with validator consensus keys where the byte cost multiplies.
* Before that, offer Falcon-1024 only as an opt-in, experimental key type with a versioned name.
* Skip ML-DSA-44. It saves only 27% per signature (29% with the public key) and drops to category 2.
* Do not build consensus signature aggregation now. A smaller signature is the cheaper lever at Cosmos validator-set sizes. Revisit once Ethereum's lean consensus ships.
* For size, start with the node-local savings: store commits once and trim IBC updates. Then prune old signatures. Offer post-quantum checkpoints as an option with a stated classical window, not as the default.
* Watch the gap other chains are closing on accounts: in-place key migration.

## Caveats

* Relative timings come from Cloudflare's table and are rough. The absolute numbers are from one machine.
* FIPS 206 status: no public draft was found, and NIST's own page lists no publication. NIST's September 2026 plan moves key generation and signing to fixed-point arithmetic, so the final FN-DSA will differ from the Falcon measured here.
* The chain survey relies mostly on crypto news coverage, not project specs. Treat dates as targets that may slip.
* The liboqs Falcon build signs with hardware floating point. A side-channel-safe build with emulated floating point would sign slower than measured.
* The Falcon commit sizes are arithmetic (validators x signature size), not measurements.
* Aggregation figures come from repository READMEs, paper abstracts, forum posts and BNB's report. None is an audited benchmark, and the leanVM numbers vary between repository copies. The Aerie and Akita results are preprints with classical random-oracle proofs only. The ePrint PDFs could not be opened, so their figures come from abstract pages and READMEs.
* The size-reduction figures use CometBFT v0.40.0 encoders with generated keys. Evidence sizes vary by about 1 KB between runs. Yearly storage is arithmetic. The BLS and compact-relay gains are estimates.
* The checkpoint prototype is a test app on an in-process network of four validators. It keeps the sign-once record in memory, and does not cover validator-set changes, slashing, crash recovery or the retry path. It enforces checkpoints only in `ProcessProposal`, and a follow-up test showed a forged classical commit then records a checkpoint nobody signed. The tests do not assert that the nodes agree with each other, which check rejects each bad checkpoint, or a signer address that is not registered. No light client or IBC client verifies checkpoints yet.
* The evidence test used default limits, on the peer gossip path and the RPC path. The RPC test asserts only that an error comes back. The libp2p transport was not tested.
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
* [Algorand: post-quantum track record](https://algorand.co/post-quantum-track-record-algorand)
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
* [Aggregating Falcon Signatures with LaBRADOR](https://eprint.iacr.org/2024/311)
* [a16z crypto: lattice SNARK aggregation](https://a16zcrypto.com/posts/article/fast-post-quantum-signature-aggregation-with-lattice-snarks)
* [Stellar discussion #1830: Falcon and LaBRADOR](https://github.com/orgs/stellar/discussions/1830)
* [SoK: The Landscape of Post-Quantum Multi-Party Signature Aggregation](https://eprint.iacr.org/2026/2222)
* [GOAT research: survey of Ethereum's post-quantum consensus](https://hackmd.io/@goatresearch/H1G2tOCwGx)
* [Domain Specific Post Quantum Signatures for Blockchains](https://arxiv.org/pdf/2609.24689)
* [BNB Chain: BSC post-quantum migration report](https://www.bnbchain.org/en/blog/bsc-post-quantum-cryptography-migration-report)
* [Blockonomi: BSC test cuts throughput by 40%](https://blockonomi.com/bnb-smart-chains-post-quantum-cryptography-test-cuts-throughput-by-40/)
* [ethresear.ch: lattice-based signature aggregation](https://ethresear.ch/t/lattice-based-signature-aggregation/22282)
* [Aerie: Efficient Aggregation of Falcon Signatures](https://eprint.iacr.org/2026/2501)
* [Aggregating ML-DSA Signatures Without Recursion](https://eprint.iacr.org/2026/2936)
* [Archive Certificates for ML-DSA-87 Authorizations](https://eprint.iacr.org/2026/2739) and [qlyphs/geode](https://github.com/qlyphs/geode)
* [Delving Bitcoin: PQ provers for P2PKH outputs](https://delvingbitcoin.org/t/pq-provers-for-p2pkh-outputs/2287)
* [alpenlabs/pq-analysis-benchmarks](https://github.com/alpenlabs/pq-analysis-benchmarks)
* [Babylon: checkpointing vote extensions](https://github.com/babylonlabs-io/babylon/blob/HEAD/x/checkpointing/vote_extensions/vote_ext.go)
* [cometbft/cometbft v0.40.0](https://github.com/cometbft/cometbft/tree/v0.40.0)
* [pornin/go-fn-dsa](https://github.com/pornin/go-fn-dsa)
* [Indra4091/falconGo](https://github.com/Indra4091/falconGo)
* [NIST pqc-forum: New plan for FN-DSA](https://groups.google.com/a/list.nist.gov/g/pqc-forum/c/7z-y5qp-W2Y)
* [Unchained: Solana aims for recovery keys by March 2027](https://unchainedcrypto.com/solana-puts-a-date-on-quantum-defense-aiming-for-recovery-keys-on-mainnet-by-march-2027/)
* [Crypto Briefing: Tron post-quantum signatures on testnet](https://cryptobriefing.com/tron-post-quantum-signatures-testnet/)
* [Crypto Briefing: BNB Chain post-quantum roadmap](https://cryptobriefing.com/bnb-chain-post-quantum-security-roadmap/)
* [Crypto Briefing: Ethereum pqai27 proposal](https://cryptobriefing.com/ethereum-post-quantum-pqai27-2027-target/)
* [Ethereum Foundation: protocol priorities](https://blog.ethereum.org/2026/09/07/protocol-priorities)
* [Crypto Briefing: Avalanche quantum resistance](https://cryptobriefing.com/avalanche-quantum-resistance-efforts/)
* [KuCoin: Cardano post-quantum migration roadmap](https://www.kucoin.com/news/flash/cardano-publishes-post-quantum-migration-roadmap)
* [Hedera: post-quantum cryptography and blockchain](https://hedera.com/blog/post-quantum-cryptography-and-blockchain/)
* [Polkadot Fellows RFCs](https://polkadot-fellows.github.io/RFCs/print.html)
* [Algorand v5.0.0](https://algorand.co/blog/algorand-v5.0.0-is-here.-heres-what-it-means-for-you)
* [Algorand: state proofs](https://dev.algorand.co/concepts/protocol/state-proofs)
* [Blockstream: SHRINCS](https://blog.blockstream.com/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups)
