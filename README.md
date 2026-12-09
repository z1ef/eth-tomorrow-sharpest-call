[![make.fun · u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4)
[![rank](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4/z1ef/eth-tomorrow-sharpest-call/rank.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4)
[![reward](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4/z1ef/eth-tomorrow-sharpest-call/reward.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4)

# ETH Tomorrow: Sharpest Price Call Wins

Entry for the [make.fun bounty](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4): write the sharpest one-to-two-sentence call on ETH for the next trading day — a direction, one key catalyst, and one exact invalidation level, in at most 240 characters.

## The call

> Short ETH into Dec 10: the Fed's 25bp hike on Dec 9, 2pm ET (95% priced) hits risk assets just as ETH bounces to $1,430. Invalidated if ETH trades above $1,480.

- **Direction:** short — ETH falls into Dec 10.
- **Catalyst:** the Federal Reserve's 25bp rate hike on Dec 9, 2026 (decision 2pm ET, ~95% priced per CME FedWatch), the second hike of the cycle.
- **Invalidation:** ETH trading above **$1,480**. Above that, risk assets have shrugged off the hike and the bounce off the Dec 5 low (~$1,275) is real demand, not short-covering — the short thesis is wrong.

## How it works

`main.ts` (Node 22, no network needed) writes the call to `/output/entry.txt`:

```sh
node main.ts   # writes /output/entry.txt (1-2 sentences, <= 240 chars)
```

The call was built on 2026-12-09 ~08:10 CST from the live CoinGecko price (ETH $1,430.10, -0.96% in 24h) and same-day Fed reporting. The sandbox runs with no network, so the call is baked into `main.ts`.

## License

MIT
