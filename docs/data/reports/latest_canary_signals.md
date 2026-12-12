# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T07:07:33.938004+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0108` n `13`; crypto_alt avg `-0.0402` n `240`; crypto_major avg `-0.0573` n `8`; equity avg `0.0143` n `169`; fx avg `-0.0054` n `6`; index avg `0.0035` n `27`; metal avg `-0.0013` n `21`; unknown avg `-0.0456` n `1261`
- 1h: commodity avg `-0.0593` n `13`; crypto_alt avg `-0.0886` n `240`; crypto_major avg `0.1294` n `8`; equity avg `0.1654` n `169`; fx avg `-0.0022` n `6`; index avg `0.0124` n `27`; metal avg `-0.0009` n `21`; unknown avg `82.8883` n `1257`
- 4h: commodity avg `-0.1118` n `13`; crypto_alt avg `-0.2278` n `240`; crypto_major avg `0.4375` n `8`; equity avg `0.1043` n `169`; fx avg `0.0079` n `6`; index avg `-0.0048` n `27`; metal avg `0.0079` n `21`; unknown avg `-0.072` n `1217`
- 24h: commodity avg `-0.9182` n `13`; crypto_alt avg `1.0542` n `240`; crypto_major avg `1.047` n `8`; equity avg `2.0725` n `169`; fx avg `-0.0526` n `6`; index avg `0.2997` n `27`; metal avg `0.5302` n `21`; unknown avg `6.9182` n `952`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1696`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1147`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1058`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1047`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0933`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0924`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
