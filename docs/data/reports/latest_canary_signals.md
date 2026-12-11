# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T17:37:25.049732+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.033` n `13`; crypto_alt avg `0.1509` n `240`; crypto_major avg `0.1413` n `8`; equity avg `0.0281` n `169`; fx avg `-0.0137` n `6`; index avg `-0.0006` n `27`; metal avg `-0.0109` n `21`; unknown avg `3.6819` n `1273`
- 1h: commodity avg `-0.0069` n `13`; crypto_alt avg `0.5352` n `240`; crypto_major avg `0.23` n `8`; equity avg `-0.5663` n `169`; fx avg `-0.0312` n `6`; index avg `-0.0268` n `27`; metal avg `-0.0385` n `21`; unknown avg `1.7212` n `1259`
- 4h: commodity avg `-0.2759` n `13`; crypto_alt avg `0.07` n `240`; crypto_major avg `-0.3505` n `8`; equity avg `0.0949` n `169`; fx avg `-0.0845` n `6`; index avg `0.143` n `27`; metal avg `-0.1922` n `21`; unknown avg `5.7355` n `1243`
- 24h: commodity avg `-1.2864` n `13`; crypto_alt avg `-0.6237` n `240`; crypto_major avg `-2.3276` n `8`; equity avg `-0.7716` n `169`; fx avg `-0.164` n `6`; index avg `-0.0524` n `27`; metal avg `-0.3038` n `21`; unknown avg `8.128` n `998`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.186`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1219`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1175`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1102`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1021`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0939`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
