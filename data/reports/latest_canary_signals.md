# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T17:22:27.968550+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0077` n `13`; crypto_alt avg `-0.4934` n `240`; crypto_major avg `-0.5518` n `8`; equity avg `-0.0732` n `169`; fx avg `-0.0005` n `6`; index avg `-0.0041` n `27`; metal avg `-0.002` n `21`; unknown avg `38.9782` n `1271`
- 1h: commodity avg `-0.0092` n `13`; crypto_alt avg `-1.077` n `240`; crypto_major avg `-0.9538` n `8`; equity avg `-0.1351` n `169`; fx avg `0.0008` n `6`; index avg `-0.0295` n `27`; metal avg `0.0007` n `21`; unknown avg `56.8549` n `1233`
- 4h: commodity avg `-0.0201` n `13`; crypto_alt avg `0.0724` n `240`; crypto_major avg `0.1617` n `8`; equity avg `0.7782` n `169`; fx avg `-0.0006` n `6`; index avg `0.1226` n `27`; metal avg `0.0693` n `21`; unknown avg `544.2571` n `1223`
- 24h: commodity avg `0.1288` n `13`; crypto_alt avg `4.9025` n `240`; crypto_major avg `6.273` n `8`; equity avg `1.6839` n `169`; fx avg `0.045` n `6`; index avg `0.1029` n `27`; metal avg `0.1418` n `21`; unknown avg `124.9676` n `1065`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1519`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1342`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1216`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1079`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0989`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
