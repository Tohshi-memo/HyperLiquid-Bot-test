# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T22:22:29.171784+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0111` n `13`; crypto_alt avg `-0.0048` n `240`; crypto_major avg `-0.0164` n `8`; equity avg `0.0707` n `169`; fx avg `-0.0182` n `6`; index avg `0.008` n `27`; metal avg `0.0088` n `21`; unknown avg `0.0325` n `1270`
- 1h: commodity avg `-0.0985` n `13`; crypto_alt avg `0.0463` n `240`; crypto_major avg `0.1973` n `8`; equity avg `0.1014` n `169`; fx avg `-0.003` n `6`; index avg `0.0246` n `27`; metal avg `-0.0444` n `21`; unknown avg `231.5205` n `1240`
- 4h: commodity avg `-0.0785` n `13`; crypto_alt avg `-0.7996` n `240`; crypto_major avg `-0.9209` n `8`; equity avg `-1.0087` n `169`; fx avg `-0.0792` n `6`; index avg `-0.097` n `27`; metal avg `-0.3451` n `21`; unknown avg `3.9115` n `1176`
- 24h: commodity avg `0.0458` n `13`; crypto_alt avg `-1.5138` n `240`; crypto_major avg `-3.3838` n `8`; equity avg `-4.7262` n `169`; fx avg `-0.1767` n `6`; index avg `-0.5422` n `27`; metal avg `-1.4126` n `21`; unknown avg `558.8567` n `1050`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1768`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1502`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1352`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
