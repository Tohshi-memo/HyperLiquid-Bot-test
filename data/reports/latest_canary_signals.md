# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T12:37:26.391767+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0552` n `13`; crypto_alt avg `-0.013` n `239`; crypto_major avg `0.0097` n `8`; equity avg `0.021` n `168`; fx avg `0.0048` n `6`; index avg `-0.0015` n `27`; metal avg `-0.0207` n `21`; unknown avg `0.1011` n `1267`
- 1h: commodity avg `0.152` n `13`; crypto_alt avg `0.0435` n `239`; crypto_major avg `-0.0318` n `8`; equity avg `0.0257` n `168`; fx avg `-0.013` n `6`; index avg `-0.0108` n `27`; metal avg `-0.038` n `21`; unknown avg `1.5546` n `1257`
- 4h: commodity avg `0.0164` n `13`; crypto_alt avg `0.5706` n `239`; crypto_major avg `0.6942` n `8`; equity avg `1.6647` n `168`; fx avg `0.0088` n `6`; index avg `0.1083` n `27`; metal avg `0.1936` n `21`; unknown avg `3.0083` n `1247`
- 24h: commodity avg `0.0515` n `13`; crypto_alt avg `2.9506` n `239`; crypto_major avg `2.993` n `8`; equity avg `3.3807` n `168`; fx avg `0.0264` n `6`; index avg `0.2343` n `27`; metal avg `0.2129` n `21`; unknown avg `43.9312` n `1119`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0882`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0642`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0641`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0602`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0595`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0526`, n `668`, weak_sample_signal
