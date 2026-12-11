# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T06:07:31.446110+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0822` n `13`; crypto_alt avg `0.018` n `240`; crypto_major avg `-0.1721` n `8`; equity avg `-0.0301` n `169`; fx avg `-0.0207` n `6`; index avg `0.0096` n `27`; metal avg `0.0251` n `21`; unknown avg `-0.0756` n `1236`
- 1h: commodity avg `-0.1519` n `13`; crypto_alt avg `-0.2003` n `240`; crypto_major avg `-0.3943` n `8`; equity avg `0.0337` n `169`; fx avg `-0.0473` n `6`; index avg `0.0051` n `27`; metal avg `0.0385` n `21`; unknown avg `3.1292` n `1234`
- 4h: commodity avg `-0.3896` n `13`; crypto_alt avg `-0.2975` n `240`; crypto_major avg `-0.4464` n `8`; equity avg `0.3878` n `169`; fx avg `-0.0661` n `6`; index avg `-0.0093` n `27`; metal avg `0.0961` n `21`; unknown avg `2.5762` n `1208`
- 24h: commodity avg `-0.4272` n `13`; crypto_alt avg `-2.8022` n `240`; crypto_major avg `-3.5759` n `8`; equity avg `-4.0239` n `169`; fx avg `-0.1851` n `6`; index avg `-0.562` n `27`; metal avg `-1.1753` n `21`; unknown avg `588.6361` n `992`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1829`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1608`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1424`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1375`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1217`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1207`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
