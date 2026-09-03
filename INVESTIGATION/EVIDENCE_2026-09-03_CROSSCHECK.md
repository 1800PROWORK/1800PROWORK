# Evidence Record — Cross-Check of Repository Findings Against Independent On-Chain Audit

**Date:** 2026-09-03
**Evidence class:** VERIFIED (independently reproduced from primary on-chain data)
**Scope:** Cross-check of the INVESTIGATION casefile against an independent audit of the SIMBASE token (0xcE8820F5F6d4bE63Ed171f09a0b48571FFFB014D) and associated wallets, conducted 2026-08-04 through 2026-09-03.

## 1. Reproduction of the repository's negative hash test

The repository's completed deterministic hash test (HASH_TEST_SIMBASE_001.md) records that for Base address `0x1e4d2113D8E304122f2ceAA20B194d7801a84984` with `n0 = 100`:

`0x599116af7f2e65df9a2bb046a7ce5d7a228e5e36aa7051f3df8cde6d1747aff0`

**Independently recomputed 2026-09-03:** identical value, byte for byte. The repository's hash computation and its DISPROVED classification for this candidate are **reproduced and confirmed**.

## 2. New finding — SIMBASE (0xcE88…) is itself a member of the `gasSaver()` code family

The casefile lists CHAKRA (`0x823ce23d…`), CCONBASE (`0x5f4d8c4f…`), and OMDC (`0xe47434de…`) as verified carriers of the distinctive `gasSaver(uint256)` implementation and its hard-coded Keccak-256 constant.

Independent bytecode inspection of the user's own SIMBASE token (`0xcE8820F5F6d4bE63Ed171f09a0b48571FFFB014D`, Base) confirms:

- Deployed bytecode is 2,726 bytes.
- The exact hard-coded Keccak-256 constant (`0x5c53c7d6…`) is present in the bytecode as a PUSH32 constant.
- Token name on-chain: `SimBase`; `decimals() = 18`; raw `totalSupply() = 235,000,000 × 10^18` (235 million tokens).
- `owner()` is not exposed by the minimal template; ownership is renounced.

This confirms SIMBASE was deployed from the same shared template (attribution: OpenSea's token-creation tool, consistent with deployment-tool injection rather than hand-written code) and **belongs to the same code family** already documented in this repository. The code-family roster should be updated to include it.

## 3. Hash-test matrix — expanded candidate set (all negative)

`keccak256(abi.encode(candidate, uint256(100)))` was computed for every address available in the combined investigation record:

| Candidate | Result |
|---|---|
| SIMBASE (0xcE88…) user's token | no match |
| 0x1e4d2113… (Coinbase-listed "SIMBA" token) | no match (reproduces repository's negative result) |
| User's main wallet 0x5E1cf44F… | no match |
| i900protech wallet 0xC0e8d8dF… | no match |
| CHAKRA 0x823ce23d… | no match |
| CCONBASE 0x5f4d8c4f… | no match |
| OMDC 0xe47434de… | no match |
| CRASH 0x5136691B… | no match |

Additional `n` values (1, 10, 1000, 10000) were tested for the user's SIMBASE contract and main wallet: no match.

**Conclusion:** none of the addresses in the current investigation record is the preimage encoded in the `gasSaver()` constant. The preimage address remains unidentified. This is consistent with the repository's existing interpretation that the constant functions as a code-family fingerprint, not an identity fingerprint attributable to any known party.

## 4. Distinction record — two different "SIMBASE" tokens

This repository's SIMBASE track targets `0x1e4d2113D8E304122f2ceAA20B194d7801a84984` (the "SIMBA" token listed on Coinbase's asset page, reported supply 5 billion). The user's own SIMBASE token is a **different contract**: `0xcE8820F5F6d4bE63Ed171f09a0b48571FFFB014D` ("SimBase", 235 million supply, 18 decimals). These two tokens share a name but have no established on-chain relationship. Future records must not conflate them.

## 5. Transaction 0x69dba8150b8a09812873d481803875445139a3f953b3ae8a63d9fd226f9f21e1 (Base)

Plain ETH transfer, resolved and verified 2026-09-03:

- From: `0xb4807865a786e9e9e26e6a9610f2078e7fc507fb` (EOA; ~122 ETH; 1.8M+ outgoing transactions — service/exchange hot-wallet profile)
- To: `0xddfabcdc4d8ffc6d5beaf154f18b778f892a0740` (EOA; zero outgoing transactions ever)
- Value: 0.001269 ETH; no input data; no logs; status success
- Block 8462839, 2023-12-27 22:10:25 UTC

Neither address matches any address in the investigation record (both SIMBASE contracts, user wallets, code-family contracts). This transaction has **no established relationship** to the SIMBASE/gasSaver investigation and should not be treated as evidence in any track without further attribution.

## Evidence grade

- Repository hash test reproduction: **VERIFIED**
- SIMBASE (0xcE88…) code-family membership: **VERIFIED** (bytecode-level)
- Expanded hash matrix: **VERIFIED negative** — all tested candidates disproved
- Two-SIMBASE distinction: **VERIFIED**
- Tx 0x69dba815… relationship to investigation: **NONE ESTABLISHED**

## Reproduction method

- Bytecode: `eth_getCode` against Base public RPC; constant search on raw bytecode.
- Hash tests: `keccak256(abi.encode(address, uint256))` with 12-byte left-padded address word and 32-byte big-endian integer word (Keccak-256, not SHA3-256).
- Transaction: `eth_getTransactionByHash` / `eth_getTransactionReceipt` / `eth_getBlockByNumber` against Base public RPC.
