# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T16:37:36.040162+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0108` n `13`; crypto_alt avg `0.0175` n `240`; crypto_major avg `-0.1906` n `8`; equity avg `-0.0905` n `198`; fx avg `-0.0152` n `6`; index avg `-0.0082` n `27`; metal avg `-0.0231` n `21`; unknown avg `-0.2009` n `1366`
- 1h: commodity avg `-0.0735` n `13`; crypto_alt avg `0.2149` n `240`; crypto_major avg `0.1802` n `8`; equity avg `0.0948` n `198`; fx avg `-0.0214` n `6`; index avg `0.0003` n `27`; metal avg `-0.0355` n `21`; unknown avg `0.0247` n `1332`
- 4h: commodity avg `-0.1295` n `13`; crypto_alt avg `1.0389` n `240`; crypto_major avg `1.4509` n `8`; equity avg `0.6446` n `198`; fx avg `0.0213` n `6`; index avg `0.0647` n `27`; metal avg `0.0353` n `21`; unknown avg `9.3235` n `1332`
- 24h: commodity avg `-0.5579` n `13`; crypto_alt avg `3.7238` n `240`; crypto_major avg `4.3271` n `8`; equity avg `2.1729` n `197`; fx avg `0.0444` n `6`; index avg `0.1672` n `27`; metal avg `0.5584` n `21`; unknown avg `27.9485` n `1073`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1293`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1287`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1063`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0762`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0707`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0636`, n `668`, weak_sample_signal
