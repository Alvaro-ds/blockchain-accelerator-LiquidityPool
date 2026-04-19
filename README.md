# SwapApp

SwapApp is a minimal Solidity application that swaps ERC-20 tokens through a Uniswap V2-compatible router on Arbitrum.

The project is built with Foundry and focuses on a real mainnet-fork testing workflow instead of mocked liquidity or fake token contracts.

## Overview

The core contract is [`src/SwapApp.sol`](src/SwapApp.sol). It:

- receives `tokenIn` from the caller,
- approves the router,
- executes `swapExactTokensForTokens`,
- sends the output tokens directly back to the caller,
- emits a `SwapTokens` event with the swap details.

The integration test is in [`test/SwapApp.t.sol`](test/SwapApp.t.sol).

## Real Arbitrum Fork Testing

This swap flow was tested by forking the real Arbitrum network with a live RPC endpoint and using real protocol/token addresses.

That means the test does not rely on mocks for liquidity, pricing, or token balances. Instead, it interacts against a fork of Arbitrum One using:

- real RPC access to Arbitrum,
- the real Uniswap V2-compatible router address used in the test,
- the real Arbitrum stablecoin addresses for `USDT` and `DAI`,
- a real Arbitrum account that already holds `USDT` on mainnet state.

Addresses currently used in the test:

- `Router`: `0x4752ba5DBc23f44D87826276BF6Fd6b1C372aD24`
- `USDT`: `0xFd086bC7CD5C481DCC9C85ebE478A1C0b69FCbb9`
- `DAI`: `0xDA10009cBd5D07dd0CeCc66161FC93D7c9000da1`
- `USDT holder impersonated in the fork`: `0xF977814e90dA44bFA03b6295A0616a897441aceC`

Because the test runs on a forked real network state, swap execution is much closer to production conditions than a local mock-only setup.

## Project Structure

- `src/SwapApp.sol`: main swap contract
- `src/interfaces/IV2Router02.sol`: router interface used by the contract
- `test/SwapApp.t.sol`: Foundry integration test on an Arbitrum fork

## Requirements

- [Foundry](https://book.getfoundry.sh/getting-started/installation)
- An Arbitrum RPC URL

## Install Dependencies

```bash
forge install
```

## Build

```bash
forge build
```

## Run the Tests

You can run the suite against an Arbitrum fork by passing your RPC directly:

```bash
forge test -vvvv --fork-url <ARBITRUM_RPC_URL>
```

Or by exporting an environment variable first:

```bash
$env:ARBITRUM_RPC_URL="<your_arbitrum_rpc>"
forge test -vvvv --fork-url $env:ARBITRUM_RPC_URL
```

The current test performs a `USDT -> DAI` swap on a forked Arbitrum state and verifies that:

- the contract stores the router address correctly,
- the user spends `USDT`,
- the user receives `DAI`.

## Notes

- This repository is designed for educational and testing purposes.
- Since the test depends on forked mainnet state, results can vary if liquidity conditions or onchain state change over time.
- A valid RPC provider is required to reproduce the real-network fork test.
