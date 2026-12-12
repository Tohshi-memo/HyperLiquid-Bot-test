# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T14:52:25.239676+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.004` n `13`; crypto_alt avg `0.0741` n `240`; crypto_major avg `0.0292` n `8`; equity avg `-0.0376` n `169`; fx avg `0.0009` n `6`; index avg `-0.0012` n `27`; metal avg `0.0023` n `21`; unknown avg `0.1643` n `1275`
- 1h: commodity avg `0.0359` n `13`; crypto_alt avg `0.5258` n `240`; crypto_major avg `0.4019` n `8`; equity avg `0.0936` n `169`; fx avg `0.0021` n `6`; index avg `0.0095` n `27`; metal avg `0.0238` n `21`; unknown avg `0.1507` n `1263`
- 4h: commodity avg `0.0581` n `13`; crypto_alt avg `0.2042` n `240`; crypto_major avg `0.5426` n `8`; equity avg `0.2209` n `169`; fx avg `0.0102` n `6`; index avg `0.0146` n `27`; metal avg `0.0337` n `21`; unknown avg `18.6292` n `1231`
- 24h: commodity avg `-0.1496` n `13`; crypto_alt avg `0.8283` n `240`; crypto_major avg `3.252` n `8`; equity avg `1.0648` n `169`; fx avg `-0.05` n `6`; index avg `0.1029` n `27`; metal avg `0.2662` n `21`; unknown avg `0.9617` n `1109`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1658`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1222`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1218`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1078`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0977`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0974`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
