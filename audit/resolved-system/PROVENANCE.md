# Resolved system — provenance

All source below was fetched as **verified source** from Etherscan (chainid 1) at review time
and is the exact code compiled into the deployed bytecode (no proxies; verified match).

| Folder | Address | Contract |
|--------|---------|----------|
| `V3Vault/`            | 0x36AEAe0E411a1E28372e0d66f02E57744EbE7599 | V3Vault (target) |
| `V3Oracle/`           | 0x31c8ae1e4d7a1788536ac19c92ce3ebae3f4731f | V3Oracle |
| `InterestRateModel/`  | 0xd0524a77c8e2bd22b1f57268fd6bea1973ac7927 | InterestRateModel |
| `LeverageTransformer/`| 0xa9bfa7bf4549fed3dec487686a431a721db44bb7 | LeverageTransformer (+Transformer, Swapper) |

Only project (`src/`) sources are included; unchanged upstream libraries (OpenZeppelin,
Uniswap v3-core/v3-periphery, Permit2) were reviewed in place and are omitted here for brevity.
`Math.mulDiv` was confirmed byte-identical to the canonical OpenZeppelin implementation.
