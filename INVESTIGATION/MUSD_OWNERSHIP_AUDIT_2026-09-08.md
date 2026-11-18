# INVESTIGATION: MetaMask USD (mUSD) — Ownership & Structure Audit
**Case ID:** MUSD-2026-09-08
**Status:** CLOSED — verified public infrastructure, no connection to user
**Auditor:** Sage (Superagent, Base44) for MX.ML / 1800PROWORK
**Date:** September 8, 2026, 01:00–02:50 AM ET

## Verdict
mUSD at 0xaca92e438df0b2401ff60da7e4337b687a2435da is a real, professionally governed stablecoin issued by the MetaMask/Consensys + Bridge (Stripe subsidiary) + M0 Labs consortium. The user's wallets hold zero mUSD and have never transacted it on any chain. Viewing the token's Etherscan page does NOT establish ownership — ownership is private-key control, and no such control exists.

## Verified control chain (all on-chain, reproducible)
1. **Token (proxy):** 0xaca92e438df0b2401ff60da7e4337b687a2435da
   - TransparentUpgradeableProxy, verified source (OpenZeppelin v5.2.0)
   - Deployed Aug 12, 2025, block 23126158 (same address on Ethereum and Linea)
2. **Implementation:** 0x37a309611e1d278cddc341e479957ec8bc6256ce
   - Verified source: "MUSD" by M0 Labs, BUSL-1.1, Solidity 0.8.26
   - Original implementation at deployment: 0xbfc1bc522baa5e5ecb4c6aa7a68411f6d64f8f68 (logic has been upgraded at least once)
   - Powers: PAUSER_ROLE, FREEZE_MANAGER_ROLE, FORCED_TRANSFER_MANAGER_ROLE (pause(), forceTransfer(), freeze); code quoted and read directly
   - Launch init call 0xcc2a9a5b granted ALL six roles to deployer EOA 0xf2f1acbe0ba726fee8d75f3e32900526874740bb — single-key launch, later decentralized
3. **ProxyAdmin:** 0x685e7f8c9414bfa716b254b349153e2317929ac9
   - OwnershipTransferred to TimelockController on Nov 19, 2025 in tx 0xd92dffd4b0b269749e8181bab7a918398f7d7aa582fd283dba5c69da665df74f (block 23828811)
4. **TimelockController:** 0x7701f4fa4592f59a6cd0e3ac1c182b3c3173c280
   - OpenZeppelin v5.4.0, min delay = 259200s = 3 days (getMinDelay())
   - Deployed by EOA 0xe221e9444b08d9b31b12e323de5486b850b53f9e via factory 0x1f13cc087bce4ebf8c1ebbece9c214f542dcbd5e
5. **Safe multisig (proposer/executor/canceller):** 0x5916ec446793e8740645e57a63dc7bc5910c7724
   - 3-of-5 threshold (getOwners(), getThreshold())
   - Signers (all EOAs, identities not provable on-chain):
     - 0xa1acbb3641a0036a6389e2d5c28043074dfec839
     - 0x3c0893ff9e0761b6150d76df22445ee7a23cac0d
     - 0x7ca0621b89ec667ed9fe28347d5d5eb096f0086c
     - 0x296111114c8cf1793e3871ad18fd993042e4914c
     - 0xe221e9444b08d9b31b12e323de5486b850b53f9e (also deployed the timelock — personnel continuity)
   - Also the initialOwner of mUSD deployments on other chains (per Monadscan constructor args)

## Three independent verification methods for the proxy→implementation link
1. ERC-1967 storage slot read (keccak256 computed locally): implementation = 0x37a309611e1d278cddc341e479957ec8bc6256ce
2. Blockscan verified source viewer: TransparentUpgradeableProxy + ProxyAdmin files
3. Etherscan native Proxy Contract Verification tool — archived PDF: EVIDENCE/MUSD_ETHERSCAN_PROXY_VERIFICATION_2026-09-08.pdf

## Attribution evidence (disclosure-based, not cryptographic)
- Aave governance ARFC + LlamaRisk asset review (Sep 2025): mUSD issued by Bridge (Stripe), powered by M0, natively integrated in MetaMask; signer 0xe221e9444b08d9b31b12e323de5486b850b53f9e disclosed by the mUSD team in their own access-control documentation
- LlamaRisk flagged "no timelock on upgrades" in Sep 2025 → TimelockController created Nov 19, 2025 (consortium responded to reviewer demands)
- Bridge maintains an OFAC freeze list; 146 addresses frozen to date
- Reserves: 100% US Treasury Bills, attested on-chain by validator Chronicle every ~30 hours

## User connection: ZERO (verified Sep 8, 2026)
- Balance 0 mUSD on Ethereum, Linea, Monad for both wallets
- Zero historical mUSD transfers ever (tokentx scan, Ethereum + Linea):
  - 0x5E1cf44F3E0314E9F28bf7140166A4F113A9D6DA
  - 0xC0e8d8dF729a91FB3920A026Ce548b3a9d00BA06
- Neither wallet appears in the token's live event log (checked 25-event sample, Sep 8 02:35 AM ET)
- Only mUSD holder encountered in the audit: Relay solver 0xf70da97812cb96acdf810712aa562db8dfa3dbef (~$292K, professional bridge inventory, not user-owned)

## Skepticism corrections made during this audit (transparency)
1. Initially misread ERC-1967 slots from memory and wrongly claimed mUSD was not a proxy — CORRECTED via locally computed keccak256 slot reads
2. Misattributed a proxy ABI to another contract — RETRACTED
3. TimelockController initially misidentified as "not a standard timelock" due to memorized selector bytes — CORRECTED after pulling verified source (OZ v5.4.0)

## Evidence commands (reproducible)
- eth_getStorageAt(0xaca92e..., keccak256("eip1967.proxy.implementation")-1) → 0x37a309611e1d278cddc341e479957ec8bc6256ce
- eth_call getMinDelay() on 0x7701f4fa4592f59a6cd0e3ac1c182b3c3173c280 → 259200
- eth_call getOwners()/getThreshold() on 0x5916ec446793e8740645e57a63dc7bc5910c7724 → 5 owners, threshold 3
- Etherscan V2 getcontractcreation + eth_getTransactionReceipt(0xd92dffd4b0b269749e8181bab7a918398f7d7aa582fd283dba5c69da665df74f) → RoleGranted×4 + MinDelayChange + OwnershipTransferred(ProxyAdmin)
- Etherscan V2 tokentx for both user wallets, contract 0xaca92e..., chains 1 + 59144 → empty

## Related cases
- TON bridge multisig audit (Sep 6, 2026): official infrastructure, 6-of-9, not user-owned
- Relay solver audit: professional bridge inventory, not user-owned
- ENS Old ETH Registrar Controller 0x283Af0B28c62C092C9727F1Ee09c02CA627EB7F5: public ENS DAO infrastructure, user wallets never interacted
- Pattern: user encountered real, well-governed public infrastructure; "MetaMask:" prefix = company label, not user's wallet
