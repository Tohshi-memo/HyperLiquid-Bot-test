# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T04:37:50.591184+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0053` n `13`; crypto_alt avg `0.1082` n `240`; crypto_major avg `-0.0343` n `8`; equity avg `-0.0739` n `170`; fx avg `0.0013` n `6`; index avg `-0.0075` n `27`; metal avg `-0.013` n `21`; unknown avg `-0.2256` n `1279`
- 1h: commodity avg `-0.0529` n `13`; crypto_alt avg `0.1994` n `240`; crypto_major avg `0.1122` n `8`; equity avg `-0.0028` n `170`; fx avg `-0.0112` n `6`; index avg `0.0124` n `27`; metal avg `-0.0364` n `21`; unknown avg `2.1144` n `1247`
- 4h: commodity avg `-0.0409` n `13`; crypto_alt avg `-0.4042` n `240`; crypto_major avg `-0.8496` n `8`; equity avg `-0.4704` n `170`; fx avg `0.0244` n `6`; index avg `-0.0237` n `27`; metal avg `-0.1946` n `21`; unknown avg `5.823` n `1245`
- 24h: commodity avg `-0.1463` n `13`; crypto_alt avg `2.0027` n `240`; crypto_major avg `0.082` n `8`; equity avg `1.8287` n `170`; fx avg `-0.0771` n `6`; index avg `0.2653` n `27`; metal avg `0.0625` n `21`; unknown avg `285.9365` n `1096`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1611`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.15`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1411`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1303`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1283`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.123`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
