[![Qavvi. Post-quantum infrastructure for Solana.](./capsules.jpg)](https://qavvi.xyz/developers)

**Qavvi Capsules** gives Solana developers a way to check a payment before a wallet signs it and confirm what settled afterward.

Your app encrypts the payment details for a verified Intel TDX worker. The worker checks the amount and recipient against your order, then signs the review with ML-DSA-65. On mainnet, the wallet still signs the transaction with Ed25519 and settlement is public.

```sh
npm install @qavvi/capsules
```

[Payment guide](https://github.com/qavvi/qavvi-agent-kit/blob/main/docs/mainnet-payments.md) · [React integration](https://github.com/qavvi/qavvi-agent-kit/blob/main/docs/react.md) · [SDK releases](https://github.com/qavvi/qavvi-agent-kit/releases) · [npm](https://www.npmjs.com/package/@qavvi/capsules)

## $QAVVI token

Official mint address (CA) on Solana mainnet

```text
F1GWmp725bKSEuMkc2sqiMyrzR3WqdbsGsmYoR1mpump
```

[Solana Explorer](https://explorer.solana.com/address/F1GWmp725bKSEuMkc2sqiMyrzR3WqdbsGsmYoR1mpump) · [Pump.fun](https://pump.fun/coin/F1GWmp725bKSEuMkc2sqiMyrzR3WqdbsGsmYoR1mpump) · [Holder benefits](https://qavvi.xyz/network#product-roadmap)

Qavvi plans to distribute the first SOL airdrop to eligible $QAVVI holders on **January 1, 2027**. The two airdrops share 40% of verified creator fees. See the [rewards dashboard](https://qavvi.xyz/dashboard#rewards) for eligibility updates and confirmed payouts.

## Test your Solana integration

- **Will the transaction still fit?** The [Solana Readiness Action](https://github.com/qavvi/solana-readiness-action) checks signatures and estimates how much space your transaction would need with ML-DSA-44 signers. Run it offline in pull requests.
- **Do different clients agree?** [Replay 36 transactions](https://github.com/qavvi/qavvi-agent-kit/tree/main/tests/interop/solana-kit) with JavaScript and Rust. The suite covers 33 recorded Edgenet transactions and three mixed-signer fixtures for [SIMD-0759](https://github.com/solana-foundation/solana-improvement-documents/pull/759).

## Solana contributions

- [Solana Pay Kit #449](https://github.com/solana-foundation/pay-kit/pull/449) · We submitted a Rust test that checks whether an Ed25519 sender’s signature survives when an ML-DSA-44 fee payer signs second.
- [SIMD-0772 discussion](https://github.com/solana-foundation/solana-improvement-documents/pull/772#issuecomment-7931411117) · We proposed a verifier test for a late vote that arrives after a validator rotates its key. [Replay all seven cases](https://github.com/qavvi/qavvi-agent-kit/tree/main/tests/fixtures/simd0772#compare-another-implementation) and compare each step with your own client.
