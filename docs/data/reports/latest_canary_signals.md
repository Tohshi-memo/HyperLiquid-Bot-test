# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T17:22:29.270926+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0467` n `13`; crypto_alt avg `-0.0266` n `240`; crypto_major avg `-0.0688` n `8`; equity avg `-0.0074` n `169`; fx avg `0.0062` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0048` n `21`; unknown avg `0.4884` n `1278`
- 1h: commodity avg `0.1051` n `13`; crypto_alt avg `0.0149` n `240`; crypto_major avg `-0.4863` n `8`; equity avg `-0.0347` n `169`; fx avg `-0.0021` n `6`; index avg `-0.0063` n `27`; metal avg `-0.0211` n `21`; unknown avg `1.153` n `1264`
- 4h: commodity avg `0.0882` n `13`; crypto_alt avg `0.5609` n `240`; crypto_major avg `-0.1816` n `8`; equity avg `0.0688` n `169`; fx avg `0.0002` n `6`; index avg `0.0027` n `27`; metal avg `0.021` n `21`; unknown avg `0.9255` n `1247`
- 24h: commodity avg `-0.184` n `13`; crypto_alt avg `0.1752` n `240`; crypto_major avg `1.7779` n `8`; equity avg `0.4252` n `169`; fx avg `-0.0118` n `6`; index avg `-0.0199` n `27`; metal avg `0.1835` n `21`; unknown avg `0.1457` n `1109`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1635`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.112`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0891`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
