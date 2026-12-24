# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T04:07:35.025172+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0239` n `13`; crypto_alt avg `-0.1758` n `240`; crypto_major avg `0.0407` n `8`; equity avg `0.0277` n `196`; fx avg `0.0028` n `6`; index avg `-0.0021` n `27`; metal avg `-0.0025` n `21`; unknown avg `0.0156` n `1332`
- 1h: commodity avg `-0.0509` n `13`; crypto_alt avg `-0.199` n `240`; crypto_major avg `0.097` n `8`; equity avg `-0.0674` n `196`; fx avg `0.0168` n `6`; index avg `-0.0076` n `27`; metal avg `0.0016` n `21`; unknown avg `-0.277` n `1335`
- 4h: commodity avg `-0.1227` n `13`; crypto_alt avg `-0.3773` n `240`; crypto_major avg `0.016` n `8`; equity avg `-0.3478` n `196`; fx avg `0.0698` n `6`; index avg `-0.0557` n `27`; metal avg `0.1566` n `21`; unknown avg `0.0368` n `1336`
- 24h: commodity avg `-0.752` n `13`; crypto_alt avg `1.0765` n `240`; crypto_major avg `1.0673` n `8`; equity avg `1.9495` n `196`; fx avg `-0.003` n `6`; index avg `0.1679` n `27`; metal avg `0.6222` n `21`; unknown avg `3.3791` n `1096`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1272`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0941`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0771`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
