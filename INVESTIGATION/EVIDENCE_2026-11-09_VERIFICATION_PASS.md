# Evidence Pass — 2026-11-09 (UTC)

Verification of the targets and claims in "INVESTIGATION MASTER SUMMARY — CONSOLIDATED_2026-11-08".
Method: live on-chain reads (Etherscan V2, public RPC, contract source endpoints). No claim accepted from the source document without independent confirmation.

Evidence classes: VF (verified fact), DA (derived analysis), HYP (hypothesis), UNR (unresolved), INV (invalidated).

---

## 0. Tooling coverage discovered during this pass (VF)

Etherscan V2 with the free-tier key reaches these chains fully:
- Polygon (137): OK
- Arbitrum One (42161): OK
- Linea (59144): OK

Still paywalled on free tier (require alternate RPC/indexer):
- Base (8453), BNB Chain (56), Optimism (10), Avalanche (43114)

Consequence: full transaction histories for Polygon, Arbitrum and Linea are now obtainable programmatically. Base and BNB history still require Blockscout via browser or a paid plan.

---

## 1. Target A — 0x163e2dC51Cd7ca2516074954a02e8eA6952f7d79 (VF)

The source document classes this as an Ethereum "address" with unconfirmed contract identity.

Verified:
- It is a CONTRACT, not a wallet. `eth_getCode` returns 3,873 bytes.
- ETH balance: 0. Nonce: 1.
- Created at block 24490426 (2026-02-19) by 0xaf7630c95ac63b855935c235ede20130a981c9c4 (nonce 35) through factory 0x2c267c95744fa3dcf675f44d31eeaf5174a8eab7 (unverified source).
- Source code is NOT verified on Etherscan (empty ContractName, empty source).
- Creation transaction: 0x929980a5f99fea8d0faa71903be91da9fe63f413ec0ce5ca8d046c6716dd68e3.
- Constructor arguments bind two well-known contracts:
  - 0x66a9893cc07d91d95644aedd05d03f95e1dba8af (Uniswap Universal Router)
  - 0x000000000022D473030F116dDEE9F6B43aC78BA3 (Permit2)
- Token transfers involving this address: 0 (entire history).

Interpretation (DA): a Uniswap + Permit2 swap-helper contract deployed February 2026 by a low-activity deployer through an unverified factory. No evidence it is connected to any user wallet.

---

## 2. The "associated transaction" claim is INV (INV)

Source document associates tx 0xb01fa25c1531b1eb3d4db087da16b7620b338aefc21fc4c8c88c814f8d6b236f with Target A.

Verified:
- from: 0xb01caEa8c6C47bbf4F4b4c5080Ca642043359C2E (MetaMask: Gas Station 2)
- to: 0x28670124140c42425c12779ce8e564f926f57cbd
- value: 0.000920006821735815 ETH
- status: success, gasUsed 21,000, no logs
- block 26309074

The transaction does not involve 0x163e2dC51Cd7ca2516074954a02e8eA6952f7d79 in any capacity. It is a MetaMask gas-infrastructure transfer. The association in the source document is invalid.

---

## 3. Base targets (VF)

### 0x185CfaFca1F2D364C1ACB7d568B0f221623d40Ed ("Simbase.base.eth")
- EOA on Base (no code).
- ETH: 0.002423305901079695.
- Nonce: 4,086 (i.e. ~4,086 sent transactions), not the 3,150 reported.
- SIMBASE token balance: 0.
- No transaction link to any wallet in the verified user set has been established.

### 0x5C16384341D3A8d3796E8524Af5615f96529f44F
- EOA on Base (no code).
- ETH: 0. Nonce: 0.
- No history of any kind. The "INCOMPLETE" target is an empty address.

### Basename resolution — UNR (method failure, not a negative result)
Resolution attempted via the Base ENS registry 0x00000000000C2E074eC69A0dFb2997BA6C7d2e1e.
Control test with i900protech.base.eth (known registered) also returned no resolver, so the probe path itself is invalid on Base. No conclusion may be drawn about simbase.base.eth until resolution is performed through BaseScan or the Basenames registrar.

---

## 4. Funding path — VERIFIED (VF)

The source document reports Coinbase → 0x2DA95a01...53cC6512B → 0x5E1cf44F3E0314E9F28bf7140166A4F113A9D6DA.

Confirmed with full addresses:
- Ethereum, 2024-10-31 08:08 UTC: 0x121b7c36c7e6237596ccc70d0006fa136eb30fa8 sent 0.11386654425555727 ETH to 0x5E1cf44F3E0314E9F28bf7140166A4F113A9D6DA.
  - tx 0x74f9f90423279aac6818aaab2bbaeabcd0b0c82f86bcd183f99300907e2414cb
- 0x121b7c36c7e6237596ccc70d0006fa136eb30fa8 (nonce 154, balance 0) was itself first funded 2022-05-18 by 0xddfAbCdc4D8FfC6d5beaf154f18B778f892A0740 (Coinbase 23).
- Polygon, 2024-10-31 10:27 UTC: 0x2da95a01e69880c97b49d207240a93353cc6512b sent 1.184529 POL to 0x5E1cf44F3E0314E9F28bf7140166A4F113A9D6DA.
  - tx 0x7a7c56ff942fe56c5247008401aa2fdc788d70e372ce8860c72b1d62a76392b9

This is the first Ethereum and first Polygon transaction of the wallet in both cases. The Coinbase-origin claim stands.

---

## 5. Full transaction histories (VF)

Pulled in full via Etherscan V2, pages exhausted:

### Polygon (137)
- Total transactions: 1,632 (74 sent, 1,558 inbound)
- Range: 2024-10-31 → 2025-11-30
- Sent destinations (top): 0x6131b5fae19ea4f9d964eac0408e4408b66337b5 (25), 0xec7be89e9d109e7e3fec59c222cf297125fefda2 (5), 0x663dc15d3c1ac63ff12e45ab68fea3f0a883c251 (4), 0xc2132d05d31c914a87c6611c10748aeb04b58e8f (3)
- Sent methods (top): approve (32), swap(tuple execution) (22), native 0x transfers (6), execute(bytes,bytes[],uint256) (5), strictlySwapAndCall (4), swapSimpleMode (3)

### Arbitrum One (42161)
- Total: 734 (43 sent, 691 inbound)
- Range: 2024-10-31 → 2025-02-27
- Sent destinations (top): 0x6131b5fae19ea4f9d964eac0408e4408b66337b5 (19), 0xef4fb24ad0916217251f553c0596f8edc630eb66 (2), 0x9623063377ad1b27544c965ccd7342f7ea7e88c7 (2)
- Sent methods (top): approve (20), swap(tuple execution) (17), createSaltedOrder (2), swapSimpleMode (2)

### Linea (59144)
- Total: 44 (0 sent, 44 inbound)
- Range: 2024-11-01 → 2024-12-27
- Receive-only chain in the wallet's history.

Protocol map (DA): the wallet's DEX activity is dominated by KyberSwap's aggregation router 0x6131b5fae19ea4f9d964eac0408e4408b66337b5 (44 calls across Polygon and Arbitrum combined), with 1inch settlement 0x663dc15d3c1ac63ff12e45ab68fea3f0a883c251, Uniswap Universal Router 0xec7be89e9d109e7e3fec59c222cf297125fefda2, 1inch limit-order 0xef4fb24ad0916217251f553c0596f8edc630eb66, and LI.FI diamond 0x1231deb6f5749ef6ce6943a275a1d3e7486f4eae.

Correction to earlier notes: Polygon nonce was previously read as 74 sent transactions and the source document's "1,632 reported transactions" refers to the TOTAL across sent and inbound (1,632 exactly), which is now confirmed.

---

## 6. January 28 2025 "DEX returns" — corrected (VF + INV)

Source document claims sequential POL returns of 347.86, 586.46 and 329.65 on 2025-01-28.

Verified for the full 2025-01-27 00:00 → 2025-01-29 00:00 UTC window (blocks 67184156–67274156):
- 2025-01-27 05:27 — inbound 2.455159 POL from 0x28b8b528844e537aa8c87b7455b12b6332e73362, tx 0x59dcb8e8b3a42086245181dba23b19ede56eec85bec7e591247db7c3fb670c53
- 2025-01-28 06:20 — KyberSwap swap on 0x6131b5fae19ea4f9d964eac0408e4408b66337b5, tx 0x0d97c09610ee4c203eb8c6b66bc2de1309d80befc906a8c1d89d96b089b8a36e
- 2025-01-28 06:20 — approve USDC 0x3c499c542cef5e3811e1192ce70d8cc03d5c3359, tx 0x08b3cb57bc0303896eb71ca441ee3e6991b51c781096db406aab190cd62e6d2d
- 2025-01-28 06:21 — Uniswap UR execute, tx 0xfbc2a17a7810857c55ce99d4585a1f0d05d862a5c9e3f01e83c0760d6ecae8f4
- 2025-01-28 06:22 — approve 0x79375c41d88f839f551457145066096c5c8944bc, tx 0x163ea64b0cee34f13d5274dd2175b4ca04d2fc6e692fac161822ec865496c43c
- 2025-01-28 06:22 — Uniswap UR execute, tx 0xcc685fc1acc0a6ce15d0b66e41a669fa2bf078bf779c23769c4e05cc6c5a7483
- 2025-01-28 19:17 — inbound 2.341294 POL from 0xf68babf6936d8a5fa387769f658dfaa49e42daa5, tx 0x4f7428c4f6ed13dd1a122cd93e0bb689e0c1006070377884abbed6a5f2e25af9

No 347.86, 586.46 or 329.65 POL transfers exist on that date. The claimed figures are not native POL received. Native POL inflows that day total 4.796453 POL. The "DEX returns" framing is invalid (INV); the day's activity was token swapping, not POL profit.

---

## 7. November 30 2025 cross-chain claim — partially confirmed, mislabelled (VF + DA)

Source document: deBridge, WETH 0.0401490935, destination Base, fee 0.5 POL.

Verified Ethereum-side activity on 2025-11-30 18:23–18:27 UTC:
- 0xef4fb24ad0916217251f553c0596f8edc630eb66 — createSaltedOrder (1inch limit-order)
- 0x663dc15d3c1ac63ff12e45ab68fea3f0a883c251 — strictlySwapAndCall (1inch settlement)
- 0x1231deb6f5749ef6ce6943a275a1d3e7486f4eae — LI.FI diamond, method 0x1794958f (twice)
- approvals to USDC 0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48, USDT 0xdAC17F958D2ee523a2206206994597C13D831ec7, CRO 0xa0b73e1ff0b80914ab6fe0444e65848c4c34450b

Confirmed example txs:
- 0xfd4b66cecf561579fa083762236447e81d46adfa637650fc38804e524bf5d1d2
- 0xd363a74c32363303ecb9eed55d305f1e45074c4e418ee36f2075c5d11d54be31
- 0x2e2ae41db1ba377f080d2f50244c7046fd695365b814152decee9ed87718896b
- 0x20ca9de5f9b4c1b3c06bf41428e4ab4dd209574f54b2b7361f99a7e36d92e791

Interpretation (DA): the cross-chain leg was executed through LI.FI, which routes via deBridge among other bridges. "deBridge" is defensible as the route, not as the contract. The 0.5 POL fee cannot be confirmed from Ethereum-side data.

---

## 8. Intermediary 0xf081470f5C6FBCCF48cC4E5B82Dd926409DcdD67 — unproven link (UNR)

- Unverified contract, 12,810 bytes.
- Created 2023-09-13 at block 18126586 by 0x1f60c1dcacc3a6ab2e2c5551b9fc3828010892fd, tx 0x2d6d0c8fdf0a24738c4a68624df5105841f3d1f98c0036b14ea3f1b22bb9a7b7.
- Does NOT appear in 0x5E1cf44F3E0314E9F28bf7140166A4F113A9D6DA's 200 most recent Ethereum transactions (covering back to 2025-02-05).
- "Recurring intermediary" status is unproven and should be treated as an unresolved lead until an actual shared transaction is produced.

---

## 9. ENS governance contract (VF)

0xc18360217d8f7ab5e7c516566761ea12ce7f9d72 is ENSToken on Ethereum mainnet, not a proxy (ERC-1967 implementation slot zero). Identity confirmation stands; the described administrative capabilities (owner-only mint capped at 2% of supply at minimum 365-day intervals) match the published contract.

---

## 10. Wallet under ownership claim — 0x4a0e65a3eccec6dbe60ae065f2e7bb85fae35eea (UNR, user-asserted)

- Complete history: 3 inbound transactions, zero outbound, nonce 0.
- 2026-08-02 08:23 UTC: 1.98792341 ETH from 0x4976a4a02f38326660d17bf34b431dc6e2eb2327 (Binance 20), tx 0xcd2c10253758cecaecc64108aa227be14c26fb2a4c8c3aa79e4805fc93433e0b
- 2026-10-23 05:37 UTC: 0.00002974 ETH from 0xd049dd8b1abbed2b0fd3bac8a23a58e68d6c453a
- 2026-10-24 13:07 UTC: 0.00021840 ETH from 0x9e2e21e890e08f3246712c38af33217e0b3b6abf
- Current balance: 1.98817155 ETH.

User asserted 2026-11-08 that this address is theirs. Assertion recorded but NOT verified. Verification requires either access to the wallet in MetaMask or a signed challenge. Held outside the verified portfolio total until then.

---

## 11. Outstanding items

- Basename resolution for simbase.base.eth and i900protech.base.eth (correctly: i900protech.base.eth) via BaseScan/Basenames registrar.
- Base, BNB Chain, Optimism and Avalanche transaction histories (paid tier or alternate indexer required).
- Deployer-key challenge signature for 0xAEce168F44DbE83517f9161b394Dfca7AE63846c (SIMBASE 92.3% supply) — still unsigned.
- Whether 0x185CfaFca1F2D364C1ACB7d568B0f221623d40Ed is linked to any verified user wallet (no evidence yet).
