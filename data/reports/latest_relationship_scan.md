# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T14:52:36.500755+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12334`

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

- `news_risk_high->unknown_24h` score `925.1993` n `74` status `ready` deltaP `6.7708` edge `77.0548` maxDD `0.0`
- `market_context_high->unknown_4h` score `43.4167` n `128` status `ready` deltaP `4.859` edge `3.5946` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `10.2538` n `55` status `ready` deltaP `26.7835` edge `0.914` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `8.3535` n `55` status `ready` deltaP `16.733` edge `0.7441` maxDD `-9.7624`
- `market_context_high->equity_24h` score `7.2691` n `55` status `ready` deltaP `32.5852` edge `0.6303` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.0946` n `74` status `ready` deltaP `-3.8072` edge `0.3942` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.9138` n `55` status `ready` deltaP `35.2999` edge `0.048` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.8523` n `55` status `ready` deltaP `16.4678` edge `0.1386` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.7204` n `128` status `ready` deltaP `18.0259` edge `0.1315` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.543` n `74` status `ready` deltaP `27.942` edge `-0.0166` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.9902` n `74` status `ready` deltaP `19.1002` edge `-0.0016` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.8159` n `74` status `ready` deltaP `18.1979` edge `0.0046` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6988` n `74` status `ready` deltaP `12.3078` edge `0.002` maxDD `-0.0655`
- `market_context_high->metal_4h` score `0.6324` n `128` status `ready` deltaP `14.7294` edge `0.017` maxDD `-2.3332`
- `market_context_high->metal_1h` score `0.5062` n `140` status `ready` deltaP `14.4611` edge `0.0078` maxDD `-0.9622`
- `market_context_high->index_4h` score `0.4841` n `128` status `ready` deltaP `10.8613` edge `0.0146` maxDD `-0.7333`
- `market_context_high->fx_24h` score `0.1635` n `55` status `ready` deltaP `12.0739` edge `0.0119` maxDD `-1.0474`
- `market_context_high->index_1h` score `0.1456` n `140` status `ready` deltaP `12.2583` edge `0.002` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0706` n `74` status `ready` deltaP `5.2719` edge `-0.0025` maxDD `-0.221`
- `market_context_high->crypto_alt_4h` score `0.0704` n `128` status `ready` deltaP `7.1646` edge `0.0861` maxDD `-6.2396`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
