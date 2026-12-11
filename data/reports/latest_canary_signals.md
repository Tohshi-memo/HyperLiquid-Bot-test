# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T04:37:29.205188+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0001` n `13`; crypto_alt avg `0.0552` n `240`; crypto_major avg `0.1177` n `8`; equity avg `0.1198` n `169`; fx avg `0.0038` n `6`; index avg `0.0126` n `27`; metal avg `0.0256` n `21`; unknown avg `0.0347` n `1272`
- 1h: commodity avg `-0.0577` n `13`; crypto_alt avg `0.586` n `240`; crypto_major avg `0.4787` n `8`; equity avg `-0.0143` n `169`; fx avg `-0.0026` n `6`; index avg `-0.035` n `27`; metal avg `-0.0205` n `21`; unknown avg `2.8498` n `1242`
- 4h: commodity avg `-0.1935` n `13`; crypto_alt avg `0.4619` n `240`; crypto_major avg `0.3787` n `8`; equity avg `0.2924` n `169`; fx avg `-0.0103` n `6`; index avg `-0.035` n `27`; metal avg `-0.1094` n `21`; unknown avg `1.8813` n `1234`
- 24h: commodity avg `-0.1679` n `13`; crypto_alt avg `-2.0032` n `240`; crypto_major avg `-2.8757` n `8`; equity avg `-4.2112` n `169`; fx avg `-0.1279` n `6`; index avg `-0.561` n `27`; metal avg `-1.3176` n `21`; unknown avg `583.625` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1889`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1594`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1379`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.13`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1176`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1051`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
