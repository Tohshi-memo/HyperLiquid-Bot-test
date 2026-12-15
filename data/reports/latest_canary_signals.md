# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T10:37:26.696975+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0001` n `13`; crypto_alt avg `-0.0637` n `240`; crypto_major avg `0.0525` n `8`; equity avg `-0.0687` n `169`; fx avg `-0.0201` n `6`; index avg `-0.0034` n `27`; metal avg `-0.057` n `21`; unknown avg `-0.1361` n `1280`
- 1h: commodity avg `-0.0665` n `13`; crypto_alt avg `-0.0229` n `240`; crypto_major avg `0.4689` n `8`; equity avg `-0.1736` n `169`; fx avg `0.0116` n `6`; index avg `-0.0277` n `27`; metal avg `-0.0094` n `21`; unknown avg `0.3741` n `1264`
- 4h: commodity avg `-0.4305` n `13`; crypto_alt avg `0.6694` n `240`; crypto_major avg `0.7713` n `8`; equity avg `-0.3546` n `169`; fx avg `-0.0262` n `6`; index avg `-0.0508` n `27`; metal avg `0.0138` n `21`; unknown avg `0.3513` n `1190`
- 24h: commodity avg `-0.6633` n `13`; crypto_alt avg `-3.4782` n `240`; crypto_major avg `-3.365` n `8`; equity avg `-1.1101` n `169`; fx avg `0.0467` n `6`; index avg `-0.1662` n `27`; metal avg `0.1338` n `21`; unknown avg `-0.0979` n `1117`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1557`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1396`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1213`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1123`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1087`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1066`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.105`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0991`, n `668`, weak_sample_signal
