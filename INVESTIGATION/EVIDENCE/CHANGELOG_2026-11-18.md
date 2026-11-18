# Evidence bundle, 2026-11-18

## Added
- NEGATIVE_FINDINGS_2026-11-17.jsonl: five retained negatives, two independent sources each, exclusion tests, scope limited to five tracked addresses, reverify_by 2027-05-17. 3,075 bytes.
- FINDING_gasSaver_gate_2026-11-17.md: SIMBASE gate reconstructed from bytecode at 0xcE8820F5F6d4bE63Ed171f09a0b48571FFFB014D. Constant 0x5c53c7d6ea38ad0e745b72557f2752b0d8873a30c040b4f665725c033b82a3a1 at offset 0x0409, preimage abi.encode(caller, 100), 1,144 candidates tested, zero matches.
- MTM_FULL_RECORD_v3_NEGATIVES_2026-11-17.pdf: 7-page session record including the negatives register.

## Corrections carried
- Gas Station Swap 0xe3478b0bb1a5084567c319096437924948be1964 and Gas Station 2 0xb01caEa8c6C47bbf4F4b4c5080Ca642043359C2E carry MetaMask explorer labels; the Safe 0xDa12b368a93007Ef2446717765917933cEBC6080 payments of 0.1, 50.0 and 32.0 ETH were customer gas top-ups.
- Safe also deployed on Polygon and ZKsync Era, not Ethereum only.
- ARB 258,314,599.08 is the L1 slice, not total supply.

## Token two, June 5
- 0x1e4d2113D8E304122f2ceAA20B194d7801a84984, name SIMBASE, symbol SIMBA, 5,000,000,000 supply, first code block 15,380,173 = 2024-06-05 01:08:13 UTC.
- Creation tx 0x9096b5be538743d2d2c44b327719de7c3d5372ec7d6f5010d89eaa538a8f0b85, caller 0x9db64303c5d07f7ef68d18b370be1bdc0ecc3aef, factory 0x31c0282fa6d0a82ad22ab63bbacd87f62b2a9bfd.
- Code 4,870 bytes, no Ownable, no OwnershipTransferred topic, no gasSaver gate. Different template from 0xcE8820F5F6d4bE63Ed171f09a0b48571FFFB014D.
- Two launches 24h 51m apart, each from an EOA at nonce 0.

## Blocked
- Push requires a GitHub classic token with public_repo scope, entered by the owner. Never pasted in chat.
