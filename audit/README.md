# Revert Lend `V3Vault` — Security Audit

**Target:** `V3Vault` — Uniswap-V3-LP-collateralized USDC lending vault (name *Revert Lend USDC V2*, symbol `rlUSDCv2`)
**Address:** [`0x36AEAe0E411a1E28372e0d66f02E57744EbE7599`](https://etherscan.io/address/0x36AEAe0E411a1E28372e0d66f02E57744EbE7599) — **Ethereum mainnet (chainid 1)**
**Deployed:** 2025-06-19 (block 22734173) · **Compiler:** `v0.8.24` · **Verified source** (not a proxy)
**Review date:** 2026-08-20

---

## 1. Verdict

I resolved the full trust graph (4 bespoke contracts + all upstream/downstream dependencies), read every contract as verified source, empirically validated the oracle against live chain state, enumerated every externally-reachable entry point, and worked the cross-function/reentrancy/splitting compositions.

**No critical, high, or medium vulnerability qualifying under the scope (economic attack with disproportionate gain, or unauthorized access to funds/control) was found.** The core accounting rounds uniformly in the protocol's favor, all collateral-health checks are present and are backed by a manipulation-resistant Chainlink+TWAP oracle, and the single whitelisted transformer is bounded by two post-conditions (`ownerOf == vault` and a loan-health check) and holds no funds at rest.

What I did find are **operational / configuration issues that fail safe** (they cause reverts / denial-of-service, not theft), plus the inherent **full centralization** of the deployment:

| # | Severity | Title | Class |
|---|----------|-------|-------|
| L-1 | **Low** (situationally Medium) | Oracle `maxFeedAge` is shorter than the Chainlink feed heartbeat for **USDT** (badly) and **WETH** (marginally) → intermittent oracle DoS → liquidation-availability risk | Config / liveness — fails safe |
| L-2 | **Low / Informational** | `LeverageTransformer` constructor args swapped (`universalRouter` ↔ `zeroxAllowanceHolder`) → leverage-with-swap paths mis-routed / broken | Config — fails safe |
| I-1 | Informational | Entire system (vault, oracle, IRM, transformer) owned by a **single EOA**; no timelock/multisig | Centralization (out of attack scope) |
| I-2 | Informational | WBTC valued via **BTC/USD** feed (WBTC≈BTC assumption); a WBTC depeg mis-prices collateral | Accepted design risk |

**Current state:** the vault is **empty and has never been used** — `totalSupply = 0`, `debtSharesTotal = 0`, USDC balance `0`, exchange rates still at their initial `Q96`, and there has never been a single Deposit/Borrow/Repay/Liquidate/Withdraw event. The "712,700 USDC" figure from discovery is stale. Configured limits allow up to **20,000,000 USDC** lent / **2,000,000 USDC** borrowed once lenders arrive; findings are sized against those invariant-protected amounts, not against today's zero TVL.

---

## 2. Resolved system (trust graph)

Everything below was read as **verified source** on Etherscan (no unverified contract sits in the value path, so no decompilation was required). Proxies: none — every contract is a direct, non-proxy deployment.

### 2.1 Contracts

| Role | Address | Contract | Verified | Notes |
|------|---------|----------|:--------:|-------|
| **Target** | `0x36AEAe0E…E7599` | `V3Vault` | ✅ | ERC4626-style lending vault; asset = USDC |
| Oracle | `0x31c8ae1e…731f` | `V3Oracle` | ✅ | Chainlink + Uniswap-TWAP, derived-price valuation |
| Interest rate model | `0xd0524a77…7927` | `InterestRateModel` | ✅ | Kinked jump-rate model |
| Transformer (only 1 whitelisted) | `0xa9bfa7bf…4bb7` | `LeverageTransformer` (+ `Transformer`, `Swapper`) | ✅ | Leverage/deleverage in one tx during `transform()` |

### 2.2 Downstream dependencies (what the target calls / trusts)

- **Uniswap V3 NonfungiblePositionManager** `0xC36442b4a4522E871399CD717aBDD847Ab11FE88` (canonical) — collateral NFTs, liquidity ops.
- **Uniswap V3 Factory** `0x1F98431c8aD98523631AE4a59f267346ea31F984` (canonical) — pool resolution (via `PoolAddress.computeAddress`).
- **Permit2** `0x000000000022D473030F116dDEE9F6B43aC78BA3` (canonical) — signature-based deposits/repays/liquidations.
- **USDC** `0xA0b86991…6EB48` (canonical) — the single lend/borrow asset.
- **Chainlink feeds** (canonical): USDC/USD `0x8fffFF…18f6`, ETH/USD `0x5f4eC3…8419`, USDT/USD `0x3E7d1e…4e32d`, BTC/USD `0xF40300…eE88c`.
- **Reference pools** (canonical Uniswap V3): USDC/WETH-500 `0x88e6A0…5640`, USDT/WETH `0x4e68Cc…fA36`, WBTC/WETH `0xCBCdF9…62eD`.
- **Universal Router / 0x AllowanceHolder** (used only by the transformer): `0x0000000000001fF3684f28c67538d4D072C22734` and `0x3fC91A3afd70395Cd496C647d5a6CC9D4B2b7FAD` — both legitimate protocol routers, **but wired into the wrong constructor parameters** (see L-2).

### 2.3 Upstream authority (who has power over the target)

- **Owner (all four contracts):** `0x3895e33b91f19b279d30b1436640c87e300d2dac` — an **EOA** (code length 0). Ownership was set in each constructor and **never transferred** (only the constructor `OwnershipTransferred` event exists; no `OwnershipTransferStarted`). This single key can: whitelist transformers, set collateral configs, set oracle feeds/modes, set the IRM curve, withdraw reserves, and set limits. See I-1.
- **`emergencyAdmin` (vault & oracle):** currently `address(0)` (unset).
- **Whitelisted transformers:** exactly one — `LeverageTransformer` (event `SetTransformer(0xa9bfa7bf…, true)` at block 22734174).

### 2.4 Live state & configuration (read on-chain)

**Vault:** `globalDebtLimit = 2,000,000e6`, `globalLendLimit = 20,000,000e6`, `minLoanSize = 1e6`, `reserveFactorX32 = 429496729` (≈10%), `reserveProtectionFactorX32 = 214748364` (≈5%), `lastDebt/LendExchangeRateX96 = Q96` (untouched), `transformedTokenId = 0`.

**Collateral token configs** (`collateralFactorX32` / `collateralValueLimitFactorX32`):

| Token | Collateral factor | Value limit |
|-------|------------------:|------------:|
| USDC | 85.0% | none (max) |
| WETH | 77.5% | none (max) |
| USDT | 85.0% | 20% of lent |
| WBTC | 77.5% | none (max) |

**Oracle feed configs** — mode is `CHAINLINK_TWAP_VERIFY` (use Chainlink price, verify against 60s TWAP within 2%) for USDC/USDT/WBTC; WETH is the reference token (`CHAINLINK`, returns `Q96`). `maxPoolPriceDifference = 200` (2%). `sequencerUptimeFeed = 0` (correct for L1).

| Token | Chainlink feed | `maxFeedAge` | Feed heartbeat (real) | Status |
|-------|----------------|-------------:|----------------------:|--------|
| USDC | USDC/USD | 86,400 s | ~24 h | OK |
| WETH | ETH/USD | **3,600 s** | ~1 h | **Marginal** |
| USDT | USDT/USD | **3,600 s** | ~24 h | **Broken** (see L-1) |
| WBTC | BTC/USD | 86,400 s | ~1 h | OK |

**Empirical oracle validation** — `getValue(tokenId, USDC)` on live positions returns dimensionally-correct values (rules out decimals/scaling bugs):
- WBTC/USDC position #1352616 → **$4,973.09** for ~0.0601 WBTC + 801.7 USDC (implies ≈ $69.4k/BTC — matches the live BTC/USD feed). ✅
- WBTC/WETH position #1352617 → **$2,527.44** for ~0.03645 WBTC. ✅
- WETH/USDT positions **revert `ChainlinkPriceError()`** — the concrete symptom of L-1.

---

## 3. Invariants (what must hold for honest users not to be robbed)

1. **Backed lend shares.** Every `rlUSDCv2` share is minted only against USDC actually received (`_deposit`, lines 976–992). Redeemable value = `shares × lendExchangeRate / Q96`.
2. **Backed debt.** Debt shares increase only when a health check proves `collateralValue ≥ debt` (borrow/transform), and `debtSharesTotal == Σ loans[tokenId].debtShares`.
3. **Collateralization.** For every open loan, `oracle.getValue(tokenId)·collateralFactor ≥ debt` at the last mutation (with a 95% buffer on borrow).
4. **Solvency of withdrawals.** A lender can never withdraw more USDC than the contract holds (`_withdraw` line 1024–1027), nor more shares than they own.
5. **Reserve protection.** The owner can only withdraw reserves in excess of `lent × reserveProtectionFactor` (`withdrawReserves`).
6. **Value conservation in liquidation.** A liquidator receives exactly `liquidationValue` of collateral for paying `liquidatorCost`; any shortfall is charged to reserves then socialized to lenders — never invented.
7. **Manipulation-resistant pricing.** Collateral value is computed at Chainlink-derived prices, and reverts if pool spot deviates > 2% from the derived price.

I tested each of these against the code; none is breakable by an unprivileged actor (see §5–§7).

---

## 4. Findings

### L-1 (Low, situationally Medium) — Oracle staleness threshold shorter than feed heartbeat → oracle DoS → liquidation-availability risk

**Where:** `V3Oracle._getChainlinkPriceX96` (V3Oracle.sol:379–382)

```solidity
(, int256 answer,, uint256 updatedAt,) = feedConfig.feed.latestRoundData();
if (updatedAt + feedConfig.maxFeedAge < block.timestamp || answer <= 0) {
    revert ChainlinkPriceError();
}
```

**Live facts.** The **USDT** feed config has `maxFeedAge = 3600 s` (1 hour), but the USDT/USD Chainlink feed is a stablecoin feed with a ~24-hour heartbeat. At review time its last update was **7.5 hours** old, so `getValue` on any WETH/USDT (or USDT-containing) position **reverts `ChainlinkPriceError()`** — confirmed empirically for positions #1352613 / #1352615. The **WETH** config (`3600 s`) equals the ETH/USD heartbeat, so it too reverts whenever the feed skips an update.

**Impact.** `oracle.getValue` gates five call sites (`borrow`, `transform` final check, `decreaseLiquidityAndCollect`, `liquidate` health check, and the `loanInfo` view). When it reverts:
- Borrowing / opening a USDT position is **blocked** → *fails safe* (no over-borrow possible).
- **Liquidation is blocked** (`liquidate` reverts at `_checkLoanIsHealthy`, V3Vault.sol:745). This is the dangerous direction: if a WETH/USDT position is opened during a rare fresh-feed window and the feed then goes stale for hours while the collateral loses value, the position can become insolvent yet **un-liquidatable**, leaving bad debt that is ultimately socialized to lenders (`_handleReserveLiquidation`).

**Why it is not higher.** The loss is **not attacker-forced**: it requires an adverse market move during a staleness window, and an attacker cannot control Chainlink update timing. The exposure window is narrowed because the *same* freshness is required to open the loan as to liquidate it. It fails safe for every value-*taking* path, there is currently zero TVL, and the parameter is owner-fixable. Hence Low, rising toward Medium only for a live WETH/USDT book.

**Minimal fix.** Set `maxFeedAge` per feed to at least the feed's real heartbeat plus margin (e.g. USDT → ≥ 90,000 s; WETH → ≥ 4,200 s). Optionally add a grace path so that *liquidations* can proceed on a slightly-stale price while *borrows* still require freshness.

**Falsified if:** the USDT/USD and ETH/USD feeds actually update at least every `maxFeedAge` in practice (they do not — USDT was observed 7.5 h stale against a 1 h threshold).

---

### L-2 (Low / Informational) — `LeverageTransformer` router constructor arguments are swapped

**Where:** `Swapper` immutables set in the constructor; used in `Swapper._routerSwap` (Swapper.sol:86–100).

On-chain the transformer reports:
- `universalRouter() = 0x0000000000001fF3684f28c67538d4D072C22734` — this is the **0x AllowanceHolder** address.
- `zeroxAllowanceHolder() = 0x3fC91A3afd70395Cd496C647d5a6CC9D4B2b7FAD` — this is the **Uniswap Universal Router** address.

i.e. the two constructor arguments were passed in the wrong order. In `_routerSwap`, the "universal-router" branch calls `IUniversalRouter(universalRouter).execute(commands, inputs, deadline)` on what is actually the 0x AllowanceHolder (no such function → revert), and the "0x" branch does a raw `zeroxAllowanceHolder.call(swapData)` against what is actually the Universal Router.

**Impact.** `leverageUp` / `leverageDown` invocations that request a swap (`amountIn0`/`amountIn1 ≠ 0`) will mis-route and revert. Leverage **without** swaps (borrow + `increaseLiquidity`, or `decreaseLiquidity` + repay with the vault asset already matching a position token) still works. **No fund risk:** the transformer holds no funds at rest, the swap operates only on the caller's own transient borrowed funds, and any value that failed to land back in the position is caught by the vault's final `_requireLoanIsHealthy` (V3Vault.sol:571), which reverts the whole `transform`. This is a broken-feature / mis-deployment issue, not an exploit.

**Fix.** Redeploy the transformer with the two addresses in the correct parameter positions (and re-whitelist it), or use a transformer variant that stores the routers by explicit setter.

---

### I-1 (Informational) — Full centralization under a single EOA

Vault, oracle, IRM, and transformer are all owned by the same EOA `0x3895e33b…2dac`, with no timelock or multisig and `emergencyAdmin` unset. That key can whitelist an arbitrary transformer (which receives NFT approval and can call `borrow` during `transform`), rewrite collateral factors and oracle feeds, and withdraw reserves. These are powers the owner *legitimately holds*, so they are **out of the attack scope**, but they represent the dominant real-world risk to depositor funds: a compromised or malicious owner key can drain a funded vault. Recommend migrating ownership to a timelocked multisig before accepting deposits.

### I-2 (Informational) — WBTC priced as BTC

WBTC uses the BTC/USD feed (`0xF40300…`), i.e. it assumes WBTC = BTC 1:1. A WBTC depeg would over-value WBTC collateral. This is a widely-accepted design choice and not attacker-triggerable, but it is a latent collateral risk.

---

## 5. Entry-point ledger

Every externally reachable entry point on the target and its guard. "Bounded by health/ownerOf" means the operation cannot leave the system with `debt > collateralValue` or move a position NFT out of the vault.

| Entry point | Guard | Why it is safe |
|-------------|-------|----------------|
| `deposit` / `mint` (±permit2) | none (open) | Mints shares only for USDC received; share price is exchange-rate based, not balance-based → **no donation/first-depositor inflation**. Rounds shares **down**. |
| `withdraw` / `redeem` | share balance + allowance | Caps shares to `balanceOf(owner)`; reverts if `balance < assets` (can't drain lent-out funds); rounds shares **up**. |
| `borrow` | `owner==msg.sender` OR transform-mode | Health check with 95% buffer (skipped only in transform, deferred to `transform`'s final check); global/daily debt limits enforced even in transform mode. |
| `repay` (±permit2) | none (anyone may repay) | Reduces debt; rounds debt reduction **down** / cost **up**; reverts on zero shares. |
| `liquidate` (±permit2) | position must be unhealthy | Liquidator pays `liquidatorCost`, receives exactly `liquidationValue`; blocked during transform. |
| `create` / `createWithPermit` | ERC721 transfer auth | Only real Uniswap NFTs (`msg.sender==NPM` check in `onERC721Received`); creator designates loan owner. |
| `onERC721Received` | `msg.sender==NPM`, `from!=self` | Creates loan (0 debt) or, in transform mode, performs the position-replacement bookkeeping; final health checked in `transform`. |
| `transform` | `transformerAllowList` + loan owner/approval | Reentrancy-guarded (`transformedTokenId`); post-conditions `ownerOf(newTokenId)==vault` **and** `_requireLoanIsHealthy`. |
| `approveTransform` | `tokenOwner==msg.sender` | Only grants transform rights on caller's own loan. |
| `decreaseLiquidityAndCollect` | `owner==msg.sender` | Blocked during transform; health-checked after. |
| `remove` | `owner==msg.sender`, `debtShares==0` | Returns NFT only when fully repaid. |
| `withdrawReserves` | `onlyOwner` | Capped at `reserves − lent×reserveProtectionFactor`. |
| `setTransformer` / `setLimits` / `setTokenConfig` / `setReserveFactor` / `setReserveProtectionFactor` / `setEmergencyAdmin` | `onlyOwner` (setLimits also `emergencyAdmin`) | Privileged config (I-1). `setTransformer` rejects self/asset/NPM. `collateralFactor ≤ 90%`. |
| ERC20 `transfer`/`approve`/`transferFrom`, `Ownable2Step`, `Multicall` | standard | `Multicall` delegatecalls self with no `payable`/`msg.value` path → no value double-spend; cannot bypass the transform reentrancy guard. |

**Transformer entry points** (`leverageUp`, `leverageDown`): reachable only via `V3Vault.transform` (a direct call reverts because `IVault(msg.sender).asset()` is invoked on the caller). `_validateCaller` requires `tokenId == vault.transformedTokenId`. Swap targets are the two **immutable** routers only — no arbitrary-call-target primitive. No standing token allowances (each is reset to 0 after use). No funds at rest. The dormant `uniswapV3SwapCallback` validates `msg.sender` is the computed pool and only pays out tokens the contract transiently holds.

---

## 6. Dependency / composition map (multi-function sequences examined)

| State written | Read/trusted by | Composition tested | Result |
|---------------|-----------------|--------------------|--------|
| `loans[tokenId].debtShares`, `debtSharesTotal` | health checks, liquidation, interest | borrow→transform-replace→borrow; repay/borrow interleave | Debt always ≤ collateral at every mutation; replacement copies debt and re-checks health (V3Vault.sol:484–498, 570–571). |
| `lastDebt/LendExchangeRateX96` | all share/asset conversions | idle 14-month vault then first interaction; per-block freeze | First `_updateGlobalInterest` runs with `debt=0` (rate unchanged) before any debt is added → **no idle-interest bomb**; rate frozen within a block. |
| USDC balance (`totalAssets`) | reserves, utilization, withdraw solvency | donate USDC to skew utilization / reserves | Donation only becomes protocol reserves; share price is exchange-rate based → not exploitable. |
| Pool `slot0` spot tick | oracle `_getFees` fee-tick branch, 2% guard | swap to move spot tick within 2% before valuation | Fee-growth accounting is **continuous across tick crossings** (crossing flips `feeGrowthOutside` so `feeGrowthInside` is unchanged up to the attacker's own swap fees) → **no fee inflation**. Guard bounds the rest. |
| `transformedTokenId` | transform/liquidate/decrease reentrancy guards | re-enter vault via router swap mid-transform | `transform`/`liquidate`/`decreaseLiquidityAndCollect` blocked; `borrow` re-entry requires caller be the whitelisted transformer, not the router. |
| Liquidation `reserveCost` → `lastLendExchangeRate` | lender redeem value | force socialization for gain | Socialization only *reduces* lender value; no attacker gain. |

**Splitting / rounding:** every conversion (`_convertToShares` up on borrow/withdraw-cost, down on deposit/repay-credit; `_convertToAssets` symmetric) is directionally protocol-favorable, so N small calls never beat one large call. Dust repay reverts (`NoSharesRepayed`).

---

## 7. Rebuttal register (candidates killed, with citations)

| Candidate | Why it dies |
|-----------|-------------|
| ERC4626 first-depositor / donation share inflation | Share↔asset uses `lastLendExchangeRateX96` (starts `Q96`, moved only by interest/socialization), **not** `totalAssets/totalSupply`. Donations can't move share price (`_convertToShares`, V3Vault.sol:1376–1382). |
| Over-borrow via pool price manipulation | Collateral amounts are computed at `derivedSqrtPriceX96` from Chainlink prices, and `_requireMaxDifference(spot, derived, 2%)` reverts on >2% spot deviation (V3Oracle.sol:486–490). Empirically dimensionally correct. |
| Fee-value inflation via spot-tick manipulation | Uniswap fee-growth is continuous across tick crossings; moving the tick changes `feeGrowthInside` only by the attacker's own swap fees (V3Oracle.sol:542–566). |
| Value extraction through `transform`/`LeverageTransformer` | Bounded by `ownerOf(newTokenId)==vault` (V3Vault.sol:562–565) **and** `_requireLoanIsHealthy(newTokenId, debt, false)` (line 571); transformer holds no funds and has no arbitrary-call target. |
| Direct `leverageUp/Down` call to abuse another user's vault loan | `_validateCaller` requires `tokenId==vault.transformedTokenId` for vault callers; direct EOA calls revert on `IVault(msg.sender).asset()` (Transformer.sol:51–63). |
| Liquidator over-collection in partial liquidation | `_sendPositionValue` yields exactly `liquidationValue` (all-fees + proportional-liquidity math sums to `liquidationValue`; V3Vault.sol:1138–1152); `liquidationValue ≤ fullValue` always in the partial branch. |
| Reserve-socialization / bad-debt accounting error | Pre-payment reserve computation is correct: net post-liquidation reserves fall by exactly `reserveCost` (verified algebraically); `_handleReserveLiquidation` only fires on genuine shortfall (V3Vault.sol:1219–1237). |
| `onERC721Received` loan overwrite / griefing | A held NFT can't be re-sent; gifting a position to a victim leaves them a 0-debt removable NFT; core ops don't iterate `ownedTokens` (O(1) removal). |
| Rounding/precision drain via splitting | All rounding protocol-favorable; dust repay reverts. |
| Tampered OZ/Uniswap library in the value path | `Math.mulDiv` is the canonical Remco-Bloemen 512-bit implementation; verified source compiles to deployed bytecode. |
| Idle-vault interest bomb after 14 months | `_updateGlobalInterest` runs with `debt=0` before first debt is added → no jump (V3Vault.sol:1246–1288). |
| Privilege self-grant (owner/emergencyAdmin) | No public path sets owner/`emergencyAdmin`; `Ownable2Step` + `onlyOwner`. |

---

## 8. What I could not fully close / assumptions

- **Off-chain: Chainlink & the owner key.** Safety leans on (a) the Chainlink feeds reporting honest prices within `maxFeedAge` — L-1 shows the freshness *threshold* is mis-set, and a genuinely compromised feed would mis-value collateral in either direction; and (b) the owner EOA (I-1) not being malicious/compromised — it can reconfigure the oracle, whitelist a hostile transformer, or drain reserves. Neither is verifiable from the destination contract's code; both are named here as trust assumptions.
- **Universal Router / 0x AllowanceHolder internals** were treated as their canonical mainnet implementations (not re-audited); they matter only to the transformer's transient, health-bounded swaps and, per L-2, are currently mis-wired anyway.
- **Conclusions that change if assumptions are wrong:** if the owner key is a secure timelock/multisig (contrary to what's on-chain today), I-1 drops to negligible; if the feeds' real heartbeats are shorter than observed, L-1's liquidation-availability risk shrinks.

A clean on-chain result here does **not** imply the deployed system is production-safe: with the current single-EOA ownership and the L-1 freshness misconfiguration, the largest practical risks to future depositors are governance-key compromise and stale-oracle bad debt — both addressable before the vault is funded.

---

## 9. Reproduction artifacts

- `audit/resolved-system/` — the full verified source of all four bespoke contracts as reviewed.
- Live-state, event-timeline, feed-freshness, and `getValue` empirical checks were performed against Ethereum mainnet via the Etherscan V2 JSON-RPC proxy (chainid 1); the numeric results are quoted inline in §2.4 and §4.
