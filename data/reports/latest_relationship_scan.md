# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T21:52:42.444398+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10485`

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

- `market_context_high->metal_24h` score `0.2857` n `136` status `ready` deltaP `10.8149` edge `0.0595` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2446` n `140` status `ready` deltaP `6.095` edge `0.0067` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4717` n `140` status `ready` deltaP `1.7964` edge `-0.0001` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5522` n `140` status `ready` deltaP `8.7936` edge `0.0015` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6521` n `140` status `ready` deltaP `-0.1497` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.7204` n `140` status `ready` deltaP `4.1812` edge `0.0131` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9994` n `140` status `ready` deltaP `-1.9034` edge `-0.0089` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1104` n `140` status `ready` deltaP `-5.649` edge `0.003` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.6041` n `136` status `ready` deltaP `-6.5155` edge `-0.0101` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.8399` n `140` status `ready` deltaP `-2.2387` edge `-0.0041` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.4995` n `140` status `ready` deltaP `-8.4582` edge `-0.0068` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.71` n `140` status `ready` deltaP `-3.6399` edge `-0.0202` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-2.8331` n `140` status `ready` deltaP `5.7796` edge `-0.0944` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.2093` n `140` status `ready` deltaP `3.8197` edge `-0.0855` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.761` n `136` status `ready` deltaP `0.1532` edge `-0.0126` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.5641` n `140` status `ready` deltaP `-5.6801` edge `-0.0757` maxDD `-14.6755`
- `market_context_high->commodity_24h` score `-4.8013` n `136` status `ready` deltaP `-4.1463` edge `-0.1208` maxDD `-24.3688`
- `market_context_high->equity_24h` score `-5.1278` n `136` status `ready` deltaP `-3.0024` edge `-0.1077` maxDD `-23.0422`
- `market_context_high->crypto_major_1h` score `-5.255` n `140` status `ready` deltaP `-4.9187` edge `-0.0902` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-19.8559` n `136` status `ready` deltaP `-17.7083` edge `-1.0711` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
