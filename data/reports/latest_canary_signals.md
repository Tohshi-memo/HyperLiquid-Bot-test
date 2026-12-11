# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T16:22:30.819380+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0867` n `13`; crypto_alt avg `0.0871` n `240`; crypto_major avg `0.4429` n `8`; equity avg `0.4727` n `169`; fx avg `-0.0118` n `6`; index avg `0.0606` n `27`; metal avg `0.1859` n `21`; unknown avg `0.1488` n `1263`
- 1h: commodity avg `0.0351` n `13`; crypto_alt avg `0.6062` n `240`; crypto_major avg `0.954` n `8`; equity avg `0.87` n `169`; fx avg `-0.017` n `6`; index avg `0.1188` n `27`; metal avg `0.2057` n `21`; unknown avg `2.7546` n `1251`
- 4h: commodity avg `-0.0824` n `13`; crypto_alt avg `-0.0142` n `240`; crypto_major avg `-0.4278` n `8`; equity avg `0.2812` n `169`; fx avg `-0.078` n `6`; index avg `0.1206` n `27`; metal avg `-0.2236` n `21`; unknown avg `11.2944` n `1251`
- 24h: commodity avg `-1.3236` n `13`; crypto_alt avg `-1.1824` n `240`; crypto_major avg `-2.4865` n `8`; equity avg `-0.8313` n `169`; fx avg `-0.1269` n `6`; index avg `-0.0873` n `27`; metal avg `-0.3418` n `21`; unknown avg `11.8773` n `1002`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1913`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1286`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1203`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1192`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.11`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1065`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.088`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
