# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T17:52:38.174343+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0471` n `13`; crypto_alt avg `0.2747` n `240`; crypto_major avg `0.2702` n `8`; equity avg `0.2501` n `196`; fx avg `0.003` n `6`; index avg `0.0223` n `27`; metal avg `0.0384` n `21`; unknown avg `0.6506` n `1366`
- 1h: commodity avg `-0.1284` n `13`; crypto_alt avg `0.3454` n `240`; crypto_major avg `0.3857` n `8`; equity avg `0.4358` n `196`; fx avg `-0.0248` n `6`; index avg `0.0507` n `27`; metal avg `0.1528` n `21`; unknown avg `2.6924` n `1344`
- 4h: commodity avg `-0.1889` n `13`; crypto_alt avg `0.5108` n `240`; crypto_major avg `0.7876` n `8`; equity avg `1.2058` n `196`; fx avg `-0.0317` n `6`; index avg `0.1034` n `27`; metal avg `0.3469` n `21`; unknown avg `3.465` n `1324`
- 24h: commodity avg `-0.8424` n `13`; crypto_alt avg `3.0254` n `240`; crypto_major avg `3.2375` n `8`; equity avg `1.5683` n `194`; fx avg `-0.0793` n `6`; index avg `0.1718` n `27`; metal avg `0.3927` n `21`; unknown avg `6.3262` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1512`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0925`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0897`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0658`, n `668`, weak_sample_signal
