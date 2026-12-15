# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T08:52:28.071615+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0598` n `13`; crypto_alt avg `0.276` n `240`; crypto_major avg `0.426` n `8`; equity avg `-0.0673` n `169`; fx avg `0.0065` n `6`; index avg `-0.0179` n `27`; metal avg `-0.0516` n `21`; unknown avg `0.085` n `1250`
- 1h: commodity avg `-0.1029` n `13`; crypto_alt avg `0.2869` n `240`; crypto_major avg `0.3883` n `8`; equity avg `-0.1229` n `169`; fx avg `0.0212` n `6`; index avg `-0.0479` n `27`; metal avg `-0.1081` n `21`; unknown avg `0.3361` n `1200`
- 4h: commodity avg `-0.0997` n `13`; crypto_alt avg `-0.5761` n `240`; crypto_major avg `-0.4029` n `8`; equity avg `0.5696` n `169`; fx avg `0.013` n `6`; index avg `0.0963` n `27`; metal avg `0.0686` n `21`; unknown avg `0.5188` n `1177`
- 24h: commodity avg `-0.3973` n `13`; crypto_alt avg `-4.3861` n `240`; crypto_major avg `-4.399` n `8`; equity avg `-1.42` n `169`; fx avg `0.0993` n `6`; index avg `-0.204` n `27`; metal avg `-0.0032` n `21`; unknown avg `0.3847` n `1099`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1555`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1375`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1283`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1078`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1059`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0981`, n `668`, weak_sample_signal
