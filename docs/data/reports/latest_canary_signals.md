# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T00:22:32.853083+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0511` n `13`; crypto_alt avg `-0.2483` n `240`; crypto_major avg `-0.3033` n `8`; equity avg `-0.2805` n `169`; fx avg `-0.0083` n `6`; index avg `-0.0433` n `27`; metal avg `-0.0515` n `21`; unknown avg `0.6134` n `1262`
- 1h: commodity avg `-0.0586` n `13`; crypto_alt avg `0.2837` n `240`; crypto_major avg `-0.3255` n `8`; equity avg `-0.1513` n `169`; fx avg `-0.0141` n `6`; index avg `-0.0337` n `27`; metal avg `-0.1166` n `21`; unknown avg `1.6741` n `1240`
- 4h: commodity avg `0.1009` n `13`; crypto_alt avg `1.9212` n `240`; crypto_major avg `1.4503` n `8`; equity avg `2.6829` n `169`; fx avg `0.0085` n `6`; index avg `0.2211` n `27`; metal avg `0.4769` n `21`; unknown avg `1.0738` n `1136`
- 24h: commodity avg `-0.2216` n `13`; crypto_alt avg `0.7176` n `240`; crypto_major avg `3.2428` n `8`; equity avg `3.3331` n `169`; fx avg `0.0372` n `6`; index avg `0.1842` n `27`; metal avg `0.5128` n `21`; unknown avg `153.2425` n `1006`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.118`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0973`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0879`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0819`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
