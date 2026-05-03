# LiquidityPool (SwapApp)

A minimal Solidity application that swaps ERC-20 tokens and manages liquidity through a Uniswap V2-compatible router on Arbitrum.

Built with Foundry and tested against a real Arbitrum mainnet fork — no mocked liquidity, prices, or token balances.

## Overview

The core contract is [`src/SwapApp.sol`](src/SwapApp.sol). It exposes three operations:

- **`swapTokens`** — pulls `tokenIn` from the caller, approves the router and executes `swapExactTokensForTokens`, sending the output to the recipient and emitting `SwapTokens`.
- **`addLiquidity`** — pulls `USDT` from the caller, swaps half of it for `DAI` via `swapTokens`, and deposits both sides into the `USDT/DAI` pool. Emits `AddLiquidity` with the LP amount minted.
- **`removeLiquidity`** — resolves the `USDT/DAI` pair via the Uniswap factory, approves the router for the LP balance held by the contract, and burns it back into the underlying tokens.

The integration tests live in [`test/SwapApp.t.sol`](test/SwapApp.t.sol).

## Real Arbitrum Fork Testing

The suite forks Arbitrum One with a live RPC endpoint and uses real protocol/token addresses:

- `Router (Uniswap V2)`: `0x4752ba5DBc23f44D87826276BF6Fd6b1C372aD24`
- `Factory (Uniswap V2)`: `0xf1D7CC64Fb4452F05c498126312eBE29f30Fbcf9`
- `USDT`: `0xFd086bC7CD5C481DCC9C85ebE478A1C0b69FCbb9`
- `DAI`: `0xDA10009cBd5D07dd0CeCc66161FC93D7c9000da1`
- `USDT holder impersonated in the fork`: `0xF977814e90dA44bFA03b6295A0616a897441aceC`

Because execution runs against forked mainnet state, swaps and liquidity operations behave very close to production conditions.

## Project Structure

- `src/SwapApp.sol` — main contract (swap + add/remove liquidity)
- `src/interfaces/IV2Router02.sol` — Uniswap V2 router interface
- `src/interfaces/IFactory.sol` — Uniswap V2 factory interface (used to resolve the LP pair)
- `test/SwapApp.t.sol` — Foundry integration tests on an Arbitrum fork
- `foundry.toml` — Foundry configuration

## Requirements

- [Foundry](https://book.getfoundry.sh/getting-started/installation)
- An Arbitrum One RPC URL

## Install Dependencies

```bash
forge install
```

## Build

```bash
forge build
```

## Run the Tests

Pass your RPC directly:

```bash
forge test -vvvv --fork-url <ARBITRUM_RPC_URL>
```

Or export it first (PowerShell):

```powershell
$env:ARBITRUM_RPC_URL = "<your_arbitrum_rpc>"
forge test -vvvv --fork-url $env:ARBITRUM_RPC_URL
```

The current suite covers:

- `testHasBeenDeployedCorrectly` — verifies the router address is stored after deployment.
- `testSwapTokensCorrectly` — performs a `USDT → DAI` swap and checks that `USDT` is spent and `DAI` is received.
- `testCanAddLiquidityCorrectly` — adds liquidity to the `USDT/DAI` pool from a `USDT`-only input.
- `testCanRemoveLiquidityCorrectly` — adds liquidity, then burns the LP tokens and checks both sides come back to the user.

## Notes

- This repository is for educational and testing purposes.
- Because the tests depend on forked mainnet state, results can vary if liquidity or onchain state changes over time.
- A valid RPC provider is required to reproduce the fork tests.
