# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T14:07:31.935082+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `11738`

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

- `news_risk_high->unknown_1h` score `33.5607` n `37` status `ready` deltaP `-0.356` edge `2.8267` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.1718` n `37` status `ready` deltaP `28.4072` edge `0.1972` maxDD `-2.1143`
- `news_risk_high->crypto_alt_4h` score `2.8252` n `37` status `ready` deltaP `19.6193` edge `0.1633` maxDD `-2.3598`
- `news_risk_high->commodity_4h` score `1.9129` n `37` status `ready` deltaP `23.0966` edge `0.0417` maxDD `-0.2346`
- `news_risk_high->metal_4h` score `1.7145` n `37` status `ready` deltaP `25.5933` edge `0.0019` maxDD `-0.0384`
- `news_risk_high->metal_1h` score `0.8809` n `37` status `ready` deltaP `14.2742` edge `-0.0004` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.6122` n `37` status `ready` deltaP `10.8149` edge `0.0568` maxDD `-1.3663`
- `news_risk_high->fx_1h` score `0.5992` n `37` status `ready` deltaP `10.5074` edge `0.0014` maxDD `-0.0549`
- `news_risk_high->crypto_major_1h` score `0.4354` n `37` status `ready` deltaP `10.6733` edge `0.0475` maxDD `-2.3599`
- `news_risk_high->fx_4h` score `0.3497` n `37` status `ready` deltaP `15.4747` edge `-0.0004` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.3191` n `140` status `ready` deltaP `11.8619` edge `0.0553` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3824` n `140` status `ready` deltaP `3.8495` edge `0.004` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4437` n `140` status `ready` deltaP `2.3952` edge `-0.0005` maxDD `-0.7879`
- `market_context_high->fx_1h` score `-0.5503` n `140` status `ready` deltaP `1.0479` edge `-0.0017` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5536` n `140` status `ready` deltaP `8.946` edge `0.0003` maxDD `-2.8067`
- `market_context_high->index_24h` score `-0.8914` n `140` status `ready` deltaP `2.9438` edge `0.0182` maxDD `-1.5022`
- `market_context_high->commodity_1h` score `-1.0228` n `140` status `ready` deltaP `-2.0531` edge `-0.0109` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.044` n `140` status `ready` deltaP `-4.5819` edge `0.0044` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-1.1155` n `140` status `ready` deltaP `-1.9164` edge `0.0031` maxDD `-2.3332`
- `market_context_high->fx_4h` score `-1.6595` n `140` status `ready` deltaP `-0.1045` edge `-0.0033` maxDD `-1.0771`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
