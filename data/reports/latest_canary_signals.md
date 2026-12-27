# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T06:22:47.986931+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0039` n `13`; crypto_alt avg `0.137` n `240`; crypto_major avg `-0.0344` n `8`; equity avg `-0.0063` n `206`; fx avg `0.0008` n `6`; index avg `0.0001` n `27`; metal avg `-0.0011` n `21`; unknown avg `0.2268` n `1369`
- 1h: commodity avg `0.003` n `13`; crypto_alt avg `0.205` n `240`; crypto_major avg `-0.0717` n `8`; equity avg `0.0016` n `206`; fx avg `0.0137` n `6`; index avg `0.0035` n `27`; metal avg `0.0048` n `21`; unknown avg `3.1674` n `1333`
- 4h: commodity avg `-0.0173` n `13`; crypto_alt avg `0.4191` n `240`; crypto_major avg `0.1612` n `8`; equity avg `0.0795` n `206`; fx avg `0.0048` n `6`; index avg `0.0037` n `27`; metal avg `0.0262` n `21`; unknown avg `136.5326` n `1195`
- 24h: commodity avg `-0.0955` n `13`; crypto_alt avg `-0.7351` n `240`; crypto_major avg `0.1252` n `8`; equity avg `0.4077` n `203`; fx avg `-0.0173` n `6`; index avg `0.0054` n `27`; metal avg `0.0552` n `21`; unknown avg `160.0172` n `1017`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0891`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
