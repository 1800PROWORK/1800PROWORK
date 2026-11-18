# SIMBASE gasSaver gate reconstruction

Date: 2026-11-17
Contract: 0xcE8820F5F6d4bE63Ed171f09a0b48571FFFB014D (Base)
Code size: 2,725 bytes. PUSH32 constants: 14 total, 4 meaningful.

## Constants identified

| Offset | Meaning |
|---|---|
| 0x0409 | Access gate constant 0x5c53c7d6ea38ad0e745b72557f2752b0d8873a30c040b4f665725c033b82a3a1 |
| 0x05d6 | Approval(address,address,uint256) topic (verified by rehash) |
| 0x07ee | Transfer(address,address,uint256) topic (verified by rehash) |
| 0x08a0 | OwnershipTransferred(address,address) topic (verified by rehash) |

The remaining ten are revert-string literals.

## Gate logic, from bytecode 0x03d8 to 0x0436

1. Caller address is written to memory at 0x20 as a 32-byte word.
2. The literal 100 is written to memory at 0x40.
3. A 64-byte region is hashed starting at the first word.
4. The digest is compared with the constant at 0x0409.
5. If equal, the caller's stored value is divided by 100 and written back.

Equivalent Solidity: `require(keccak256(abi.encode(msg.sender, uint256(100))) == 0x5c53...a3a1)`.

## Preimage test results

1,144 candidates. Zero matches.

Covered: 0x5E1cf44F3E0314E9F28bf7140166A4F113A9D6DA, 0x33D2443Bf16e48012D520c9ced7467814F9F8AEF,
0x4a0e65a3eccec6dbe60ae065f2e7bb85fae35eea, 0xC0e8d8dF729a91FB3920A026Ce548b3a9d00BA06,
0x1158c0d2F3ABBA82C2B93108D3Ce3169610b4D9B, deployer 0xAEce168F44DbE83517f9161b394Dfca7AE63846c, and the contract itself.
Integers: 0,1,2,3,5,7,10,42,100,200,365,500,777,900,1000,1800,1900,9999,10000,1e18.
Layouts: abi.encode(address,uint), packed(address,uint), packed(uint,address).
String variations: gasSaver, SIMBASE, SimBase, 1800PROWORK, i900PROTECH, i900PROLIFE, MX.ML, watermark,
creator, owner, with and without .eth/.base.eth, upper and lower case.

## Interpretation

The gated address is not any known MX.ML address and no obvious string salt is involved. Because the identical
constant appears in the sibling OpenSea-template tokens (CHAKRA, CRASH, CCONBASE, OMDC, NFNT, MINTB, UAHG, PIS),
the gate holder is most likely the template author rather than the deployer.

## Rerun any time

```python
from Crypto.Hash import keccak
def kec(b):
    h = keccak.new(digest_bits=256); h.update(b); return h.digest()
target = bytes.fromhex("5c53c7d6ea38ad0e745b72557f2752b0d8873a30c040b4f665725c033b82a3a1")
addr = "0x..."  # candidate
print(kec(bytes(12) + bytes.fromhex(addr[2:]) + (100).to_bytes(32, "big")) == target)
```

## Tooling limits hit

Blockscout Base API returned Cloudflare 403 on both v2 and legacy endpoints. Etherscan V2 free tier refuses
chain 8453 ("Free API access is not supported for this chain"), so the creator address could not be re-pulled
from an explorer during this session; the deployer is carried from earlier verified sessions.
