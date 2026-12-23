# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T13:52:38.129481+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10066`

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

- `market_context_high->fx_1h` score `-0.293` n `116` status `ready` deltaP `2.8082` edge `-0.0012` maxDD `-0.3548`
- `market_context_high->metal_24h` score `-0.4166` n `102` status `ready` deltaP `5.4534` edge `0.0097` maxDD `-2.9576`
- `market_context_high->fx_4h` score `-0.8012` n `116` status `ready` deltaP `3.853` edge `0.0019` maxDD `-0.7573`
- `market_context_high->commodity_1h` score `-0.8122` n `116` status `ready` deltaP `-5.3996` edge `-0.0126` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.8498` n `116` status `ready` deltaP `3.0908` edge `-0.0178` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.3265` n `116` status `ready` deltaP `-3.1076` edge `-0.0082` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.6698` n `116` status `ready` deltaP `-13.8562` edge `-0.014` maxDD `-0.9491`
- `market_context_high->commodity_24h` score `-1.7236` n `102` status `ready` deltaP `-2.4612` edge `-0.1047` maxDD `-2.3222`
- `market_context_high->index_1h` score `-1.9268` n `116` status `ready` deltaP `-11.7696` edge `-0.0117` maxDD `-0.9654`
- `market_context_high->fx_24h` score `-2.4516` n `102` status `ready` deltaP `-1.0008` edge `-0.0132` maxDD `-4.8882`
- `market_context_high->metal_4h` score `-2.5183` n `116` status `ready` deltaP `-6.9018` edge `-0.0299` maxDD `-2.3824`
- `market_context_high->index_24h` score `-2.5765` n `102` status `ready` deltaP `-17.8513` edge `-0.0592` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-4.2312` n `116` status `ready` deltaP `-17.809` edge `-0.1621` maxDD `-12.931`
- `market_context_high->crypto_major_4h` score `-4.3496` n `116` status `ready` deltaP `-1.4824` edge `-0.2404` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.1823` n `116` status `ready` deltaP `-18.0983` edge `-0.1158` maxDD `-10.2987`
- `market_context_high->crypto_alt_1h` score `-5.5445` n `116` status `ready` deltaP `-11.3927` edge `-0.1385` maxDD `-13.8071`
- `market_context_high->crypto_major_1h` score `-6.6782` n `116` status `ready` deltaP `-13.2666` edge `-0.1691` maxDD `-14.9178`
- `market_context_high->crypto_alt_4h` score `-7.6078` n `116` status `ready` deltaP `-5.8347` edge `-0.2437` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-10.1048` n `102` status `ready` deltaP `-18.6479` edge `-0.6364` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-41.8721` n `102` status `ready` deltaP `-31.4236` edge `-1.8714` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
