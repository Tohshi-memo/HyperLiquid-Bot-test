# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T21:51:43.760750+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3987`

## Conditions

- `news_risk_high`: News Risk is elevated.
- `macro_risk_high`: Macro Risk is elevated.
- `risk_on_high`: Risk-On score is elevated.
- `market_context_high`: Market Context is supportive.
- `polymarket_volume_spike`: Polymarket 24h volume z-score is elevated.
- `flow_alert_high`: Flow Alert score is elevated.
- `news_and_polymarket`: News Risk and Polymarket volume spike happen together.
- `risk_on_and_context`: Risk-On and Market Context are both supportive.
- `macro_and_flow`: Macro Risk and Flow Alert are elevated together.

## Top Patterns

- `market_context_high->unknown_4h` score `980.6519` n `51` status `ready` deltaP `3.6585` edge `81.6966` maxDD `0.0`
- `market_context_high->unknown_1h` score `236.0667` n `51` status `ready` deltaP `3.4137` edge `19.6581` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `67.1594` n `51` status `ready` deltaP `68.4028` edge `5.1406` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.9447` n `51` status `ready` deltaP `65.7986` edge `4.4734` maxDD `0.0`
- `market_context_high->equity_24h` score `27.7567` n `51` status `ready` deltaP `37.6736` edge `2.0619` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.6681` n `51` status `ready` deltaP `51.0193` edge `1.7742` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.6205` n `51` status `ready` deltaP `46.7301` edge `1.3813` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.7827` n `51` status `ready` deltaP `34.0985` edge `0.4491` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.198` n `51` status `ready` deltaP `41.5748` edge `0.6098` maxDD `-3.3879`
- `market_context_high->index_24h` score `5.9416` n `51` status `ready` deltaP `38.1944` edge `0.2405` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `1.9512` n `51` status `ready` deltaP `10.7403` edge `0.2989` maxDD `-6.9613`
- `market_context_high->index_4h` score `1.8596` n `51` status `ready` deltaP `18.6962` edge `0.058` maxDD `-0.214`
- `news_risk_high->crypto_major_1h` score `1.7132` n `36` status `ready` deltaP `5.8383` edge `0.2256` maxDD `-7.7401`
- `market_context_high->crypto_alt_1h` score `1.4816` n `51` status `ready` deltaP `7.4322` edge `0.2369` maxDD `-5.387`
- `news_risk_high->metal_1h` score `0.7255` n `36` status `ready` deltaP `12.5416` edge `0.0033` maxDD `-0.116`
- `market_context_high->commodity_4h` score `0.6028` n `51` status `ready` deltaP `7.2722` edge `0.078` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.288` n `51` status `ready` deltaP `7.7316` edge `0.0008` maxDD `-0.2674`
- `news_risk_high->crypto_alt_1h` score `-0.036` n `36` status `ready` deltaP `-6.6201` edge `0.1525` maxDD `-6.039`
- `news_risk_high->fx_1h` score `-0.173` n `36` status `ready` deltaP `-0.7652` edge `0.0086` maxDD `-0.0539`
- `news_risk_high->commodity_1h` score `-0.1801` n `36` status `ready` deltaP `0.5156` edge `0.0043` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
