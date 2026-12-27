# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T03:07:33.688731+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0046` n `13`; crypto_alt avg `0.0912` n `240`; crypto_major avg `0.072` n `8`; equity avg `0.0065` n `206`; fx avg `-0.0015` n `6`; index avg `-0.0032` n `27`; metal avg `0.0048` n `21`; unknown avg `0.9563` n `1353`
- 1h: commodity avg `-0.0232` n `13`; crypto_alt avg `-0.0524` n `240`; crypto_major avg `-0.2384` n `8`; equity avg `-0.0488` n `206`; fx avg `-0.0094` n `6`; index avg `-0.0068` n `27`; metal avg `0.0075` n `21`; unknown avg `1.0827` n `1349`
- 4h: commodity avg `-0.0704` n `13`; crypto_alt avg `-0.2236` n `240`; crypto_major avg `-0.2663` n `8`; equity avg `-0.0287` n `206`; fx avg `-0.0431` n `6`; index avg `-0.0048` n `27`; metal avg `0.0155` n `21`; unknown avg `0.267` n `1319`
- 24h: commodity avg `-0.0746` n `13`; crypto_alt avg `-1.2981` n `240`; crypto_major avg `-0.6142` n `8`; equity avg `0.5472` n `203`; fx avg `-0.0367` n `6`; index avg `-0.0163` n `27`; metal avg `0.0278` n `21`; unknown avg `101.5922` n `1079`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1143`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0971`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0895`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
