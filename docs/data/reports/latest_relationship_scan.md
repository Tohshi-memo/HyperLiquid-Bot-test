# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T19:52:30.170158+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9089`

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

- `market_context_high->commodity_1h` score `-0.3395` n `108` status `ready` deltaP `-0.1497` edge `0.0037` maxDD `-0.3648`
- `market_context_high->commodity_4h` score `-0.3706` n `103` status `ready` deltaP `8.9347` edge `0.0105` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-0.5371` n `108` status `ready` deltaP `1.5525` edge `-0.0039` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.5588` n `108` status `ready` deltaP `0.0277` edge `-0.0037` maxDD `-0.4438`
- `market_context_high->metal_24h` score `-0.7089` n `100` status `ready` deltaP `2.8735` edge `0.0129` maxDD `-2.2908`
- `market_context_high->fx_4h` score `-0.8877` n `103` status `ready` deltaP `2.6522` edge `-0.0042` maxDD `-0.516`
- `market_context_high->index_1h` score `-1.3555` n `108` status `ready` deltaP `-8.4276` edge `-0.0059` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.3752` n `103` status `ready` deltaP `-5.0187` edge `-0.0171` maxDD `-1.7265`
- `market_context_high->commodity_24h` score `-1.5271` n `100` status `ready` deltaP `0.461` edge `-0.099` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.5951` n `108` status `ready` deltaP `-2.057` edge `-0.0579` maxDD `-6.6311`
- `market_context_high->index_4h` score `-1.6041` n `103` status `ready` deltaP `-13.8926` edge `-0.0093` maxDD `-0.6326`
- `market_context_high->crypto_major_1h` score `-3.0148` n `108` status `ready` deltaP `-5.1065` edge `-0.0691` maxDD `-7.8475`
- `market_context_high->equity_1h` score `-3.4146` n `108` status `ready` deltaP `-15.0976` edge `-0.0712` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.7291` n `103` status `ready` deltaP `-18.9957` edge `-0.1546` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.9496` n `100` status `ready` deltaP `-2.182` edge `-0.0281` maxDD `-5.252`
- `market_context_high->crypto_alt_4h` score `-4.0344` n `103` status `ready` deltaP `-4.73` edge `-0.178` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.321` n `100` status `ready` deltaP `-19.5113` edge `-0.0779` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.8766` n `103` status `ready` deltaP `1.0552` edge `-0.1549` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-21.6065` n `100` status `ready` deltaP `-24.0069` edge `-1.3611` maxDD `-82.2472`
- `market_context_high->equity_24h` score `-21.6753` n `100` status `ready` deltaP `-31.8302` edge `-1.0593` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
