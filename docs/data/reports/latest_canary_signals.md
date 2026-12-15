# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T14:52:32.433835+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1419` n `13`; crypto_alt avg `0.2674` n `240`; crypto_major avg `0.4667` n `8`; equity avg `-0.1845` n `169`; fx avg `-0.0053` n `6`; index avg `-0.0253` n `27`; metal avg `0.2139` n `21`; unknown avg `0.007` n `1278`
- 1h: commodity avg `0.1008` n `13`; crypto_alt avg `0.0102` n `240`; crypto_major avg `-0.3795` n `8`; equity avg `0.2068` n `169`; fx avg `-0.009` n `6`; index avg `0.0137` n `27`; metal avg `0.2452` n `21`; unknown avg `0.1114` n `1264`
- 4h: commodity avg `0.2699` n `13`; crypto_alt avg `0.7426` n `240`; crypto_major avg `1.021` n `8`; equity avg `0.5729` n `169`; fx avg `0.0103` n `6`; index avg `0.0545` n `27`; metal avg `0.1488` n `21`; unknown avg `0.2682` n `1252`
- 24h: commodity avg `-0.2517` n `13`; crypto_alt avg `-2.9679` n `240`; crypto_major avg `-2.5212` n `8`; equity avg `-2.66` n `169`; fx avg `0.1719` n `6`; index avg `-0.3012` n `27`; metal avg `0.1159` n `21`; unknown avg `0.1964` n `1115`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1583`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1455`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1327`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1024`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0978`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0964`, n `668`, weak_sample_signal
