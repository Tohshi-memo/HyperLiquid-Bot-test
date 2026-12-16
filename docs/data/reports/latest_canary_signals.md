# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T08:52:27.625896+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0936` n `13`; crypto_alt avg `-0.1242` n `240`; crypto_major avg `-0.1103` n `8`; equity avg `0.1147` n `169`; fx avg `0.0167` n `6`; index avg `0.0132` n `27`; metal avg `-0.0175` n `21`; unknown avg `0.0005` n `1278`
- 1h: commodity avg `-0.1569` n `13`; crypto_alt avg `-0.4498` n `240`; crypto_major avg `-0.2478` n `8`; equity avg `0.1051` n `169`; fx avg `0.0344` n `6`; index avg `0.0184` n `27`; metal avg `-0.1589` n `21`; unknown avg `-0.0068` n `1204`
- 4h: commodity avg `-0.0946` n `13`; crypto_alt avg `-0.6557` n `240`; crypto_major avg `-0.6226` n `8`; equity avg `0.1347` n `169`; fx avg `-0.0043` n `6`; index avg `-0.0121` n `27`; metal avg `-0.2191` n `21`; unknown avg `0.2775` n `1188`
- 24h: commodity avg `-0.1312` n `13`; crypto_alt avg `1.1904` n `240`; crypto_major avg `1.1417` n `8`; equity avg `0.4638` n `169`; fx avg `0.0969` n `6`; index avg `-0.0662` n `27`; metal avg `-0.2727` n `21`; unknown avg `0.3561` n `1134`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1743`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1568`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1559`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1315`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1268`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1178`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1173`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0791`, n `668`, weak_sample_signal
