# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T07:52:35.945419+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0188` n `13`; crypto_alt avg `0.3267` n `240`; crypto_major avg `0.3642` n `8`; equity avg `-0.0046` n `169`; fx avg `-0.0064` n `6`; index avg `-0.0091` n `27`; metal avg `-0.0859` n `21`; unknown avg `9.1136` n `1280`
- 1h: commodity avg `0.0346` n `13`; crypto_alt avg `0.39` n `240`; crypto_major avg `0.518` n `8`; equity avg `0.0777` n `169`; fx avg `-0.0481` n `6`; index avg `0.0076` n `27`; metal avg `0.034` n `21`; unknown avg `1.1506` n `1264`
- 4h: commodity avg `0.0365` n `13`; crypto_alt avg `-0.4708` n `240`; crypto_major avg `-0.3006` n `8`; equity avg `0.1328` n `169`; fx avg `-0.0783` n `6`; index avg `-0.0457` n `27`; metal avg `-0.0861` n `21`; unknown avg `0.3511` n `1220`
- 24h: commodity avg `-0.0757` n `13`; crypto_alt avg `1.9303` n `240`; crypto_major avg `1.784` n `8`; equity avg `0.2371` n `169`; fx avg `0.083` n `6`; index avg `-0.1323` n `27`; metal avg `-0.2219` n `21`; unknown avg `45.5444` n `1116`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1689`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1557`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1529`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1295`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1286`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.126`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1209`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1193`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0896`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
