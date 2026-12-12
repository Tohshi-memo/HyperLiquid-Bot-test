# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T20:07:30.183242+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0162` n `13`; crypto_alt avg `0.127` n `240`; crypto_major avg `0.0356` n `8`; equity avg `0.0294` n `169`; fx avg `0.0003` n `6`; index avg `0.0041` n `27`; metal avg `0.0008` n `21`; unknown avg `6.0686` n `1250`
- 1h: commodity avg `-0.0098` n `13`; crypto_alt avg `0.4096` n `240`; crypto_major avg `0.2338` n `8`; equity avg `0.0082` n `169`; fx avg `0.001` n `6`; index avg `0.0021` n `27`; metal avg `-0.0029` n `21`; unknown avg `4.8673` n `1242`
- 4h: commodity avg `0.0018` n `13`; crypto_alt avg `0.0543` n `240`; crypto_major avg `-0.6813` n `8`; equity avg `-0.0511` n `169`; fx avg `0.0028` n `6`; index avg `-0.009` n `27`; metal avg `-0.0001` n `21`; unknown avg `2.7937` n `1224`
- 24h: commodity avg `-0.105` n `13`; crypto_alt avg `0.4501` n `240`; crypto_major avg `1.5932` n `8`; equity avg `0.7783` n `169`; fx avg `-0.0136` n `6`; index avg `0.0281` n `27`; metal avg `0.1132` n `21`; unknown avg `1.0869` n `1075`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1615`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1331`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1169`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
