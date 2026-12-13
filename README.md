# clone-lin-uniswap-v4-donate

Experimental **LIN** clone of Uniswap v4-core `Pool.donate` leftover
(uint64-scale in-range LP fee-growth injector).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
  - `src/libraries/Pool.sol` sha256 `59c493035ad25d56f24a457e8b40d9d1e3784504b8ff13d171db1eb25c6f128e` blob `65a77a20344b700c200ea4d81e1dca050cc5a647` (BUSL-1.1)
  - `src/libraries/UnsafeMath.sol` sha256 `2de236e7ca0b9572a6b0184557565b6fd54e177224e202c727fe248785ede427` blob `ed88beca38d5ff65eff1532d5b3cf256231bb013` (MIT)
  - `src/libraries/FixedPoint128.sol` sha256 `1ca2f55160697b73bd66fd27c8724d79a57108121ce1e8a0ab8b79f38bb58fbb` blob `ef69ae80e691fd9d3245d0ed711a6270b9aeb916` (MIT)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_uniswap_v4_donate.lin`](src/lin_uniswap_v4_donate.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/uniswap_v4_donate_c11.c`](test/oracles/uniswap_v4_donate_c11.c)
- **Transpilable kernel:** [`test/oracles/uniswap_v4_donate_kernel.c`](test/oracles/uniswap_v4_donate_kernel.c)
- **Proofs (lin-open only):** `examples/uniswap_v4_donate/` and `make uniswap-v4-donate-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/Q128/Yul. Not a production Uniswap v4 Pool.

Named goldens (uint64-scale leftover of `feeGrowthGlobal += amount * Q / L`):

| id | inputs | result |
|---|---|---|
| growth(1000, 1000) | leftover of 1.0 Q | **65536** |
| collect(1000, 65536) | reconstruction | **1000** |
| growth(1, 1000) | leftover of dust | **65** rem **536** collect **0** |
| growth(997, 1000) | leftover of 997-in after 0.30% fee 3 | **65339** collect **996** |
| growth(10000, 10000) | identity | **65536** collect **10000** |
| delta(1000) | leftover of toBalanceDelta | **-1000** |
| L=0 | leftover of NoLiquidityToReceiveFees | **ok=0** |
| WAD amount | leftover of uint256 product | **ok=0** |

Amount and liquidity are function arguments (Solidity uses storage + Q128 + Yul mul).
Distinct from getFeeGrowthInside leftover, Position.update leftover, UnsafeMath leftover, and FullMath leftover.

## Reproduce proofs (in lin-open)

```
make uniswap-v4-donate-proof
```

## Not claimed

uint256 / uint128 / int128 / Q128 / Yul / unchecked wrapping.
LIN replacing Uniswap or the EVM. TVL or dollar savings. zk soundness.
getFeeGrowthInside leftover (cloned separately). Position.update leftover (cloned separately).
UnsafeMath leftover (cloned separately). FullMath leftover (cloned separately).
