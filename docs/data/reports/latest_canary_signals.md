# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T21:52:25.638656+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0019` n `13`; crypto_alt avg `0.0196` n `240`; crypto_major avg `0.084` n `8`; equity avg `-0.0382` n `169`; fx avg `-0.001` n `6`; index avg `-0.0017` n `27`; metal avg `0.0058` n `21`; unknown avg `-0.0477` n `1275`
- 1h: commodity avg `-0.0543` n `13`; crypto_alt avg `0.2805` n `240`; crypto_major avg `0.4643` n `8`; equity avg `0.3821` n `169`; fx avg `-0.0012` n `6`; index avg `0.0325` n `27`; metal avg `0.1405` n `21`; unknown avg `0.4058` n `1193`
- 4h: commodity avg `-0.2349` n `13`; crypto_alt avg `-0.4975` n `240`; crypto_major avg `-0.1101` n `8`; equity avg `-0.3093` n `169`; fx avg `0.015` n `6`; index avg `-0.0456` n `27`; metal avg `0.1423` n `21`; unknown avg `2.3111` n `1183`
- 24h: commodity avg `-1.3883` n `13`; crypto_alt avg `0.161` n `240`; crypto_major avg `-1.0724` n `8`; equity avg `1.104` n `169`; fx avg `-0.0313` n `6`; index avg `0.1286` n `27`; metal avg `0.364` n `21`; unknown avg `5.9432` n `962`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.178`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1219`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1107`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1082`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0902`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
