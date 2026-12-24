# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T13:37:31.567583+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10549`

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

- `market_context_high->metal_1h` score `-0.3641` n `143` status `ready` deltaP `4.7465` edge `0.0033` maxDD `-1.1966`
- `market_context_high->metal_24h` score `-0.4311` n `115` status `ready` deltaP `6.6848` edge `0.0273` maxDD `-3.6233`
- `market_context_high->index_1h` score `-0.5965` n `143` status `ready` deltaP `-0.0011` edge `-0.0028` maxDD `-0.8934`
- `market_context_high->fx_1h` score `-0.6913` n `143` status `ready` deltaP `-0.4994` edge `-0.0028` maxDD `-0.4518`
- `market_context_high->commodity_4h` score `-0.8053` n `143` status `ready` deltaP `5.2905` edge `-0.0076` maxDD `-2.8067`
- `market_context_high->metal_4h` score `-0.8408` n `143` status `ready` deltaP `2.6` edge `0.0082` maxDD `-2.3332`
- `market_context_high->index_4h` score `-1.615` n `143` status `ready` deltaP `-4.7075` edge `0.0045` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.7257` n `143` status `ready` deltaP `-3.7007` edge `-0.0121` maxDD `-2.2299`
- `market_context_high->fx_4h` score `-1.8499` n `143` status `ready` deltaP `-2.4838` edge `-0.0033` maxDD `-1.0771`
- `market_context_high->index_24h` score `-1.8992` n `115` status `ready` deltaP `-11.2017` edge `-0.0167` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-2.6328` n `143` status `ready` deltaP `6.4814` edge `-0.0734` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-3.1051` n `143` status `ready` deltaP `-5.3924` edge `-0.0359` maxDD `-9.6192`
- `market_context_high->crypto_alt_4h` score `-3.1166` n `143` status `ready` deltaP `4.8237` edge `-0.0803` maxDD `-22.1134`
- `market_context_high->commodity_24h` score `-3.4516` n `115` status `ready` deltaP `0.6114` edge `-0.0749` maxDD `-11.6779`
- `market_context_high->equity_4h` score `-3.4717` n `143` status `ready` deltaP `-7.7467` edge `0.0196` maxDD `-12.5811`
- `market_context_high->fx_24h` score `-4.4699` n `115` status `ready` deltaP `-6.7134` edge `-0.0259` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.7137` n `143` status `ready` deltaP `-5.6447` edge `-0.0884` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.5698` n `143` status `ready` deltaP `-6.0425` edge `-0.1071` maxDD `-15.6744`
- `market_context_high->equity_24h` score `-6.7251` n `115` status `ready` deltaP `-11.73` edge `-0.2543` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-35.7409` n `115` status `ready` deltaP `-26.3481` edge `-1.4244` maxDD `-89.602`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
