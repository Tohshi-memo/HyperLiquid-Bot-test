# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T17:07:26.865024+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.3757` n `13`; crypto_alt avg `-0.0546` n `240`; crypto_major avg `-0.1831` n `8`; equity avg `0.0086` n `169`; fx avg `-0.0058` n `6`; index avg `-0.0005` n `27`; metal avg `0.0001` n `21`; unknown avg `0.6673` n `1262`
- 1h: commodity avg `0.1028` n `13`; crypto_alt avg `0.0492` n `240`; crypto_major avg `-0.4616` n `8`; equity avg `-0.0263` n `169`; fx avg `-0.0106` n `6`; index avg `-0.0038` n `27`; metal avg `0.0004` n `21`; unknown avg `0.5771` n `1260`
- 4h: commodity avg `0.1706` n `13`; crypto_alt avg `0.5956` n `240`; crypto_major avg `-0.0936` n `8`; equity avg `0.099` n `169`; fx avg `-0.0035` n `6`; index avg `0.0038` n `27`; metal avg `0.0298` n `21`; unknown avg `0.583` n `1249`
- 24h: commodity avg `-0.1422` n `13`; crypto_alt avg `0.1484` n `240`; crypto_major avg `1.45` n `8`; equity avg `0.1136` n `169`; fx avg `-0.0349` n `6`; index avg `-0.043` n `27`; metal avg `0.1438` n `21`; unknown avg `-0.469` n `1109`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1635`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1211`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1149`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1086`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
