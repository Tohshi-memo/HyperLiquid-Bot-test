# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T00:37:33.711350+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0054` n `13`; crypto_alt avg `0.146` n `240`; crypto_major avg `0.01` n `8`; equity avg `-0.0273` n `169`; fx avg `-0.0026` n `6`; index avg `-0.0028` n `27`; metal avg `0.0075` n `21`; unknown avg `0.7937` n `1274`
- 1h: commodity avg `-0.0039` n `13`; crypto_alt avg `0.6903` n `240`; crypto_major avg `0.5166` n `8`; equity avg `0.0725` n `169`; fx avg `-0.0009` n `6`; index avg `0.0057` n `27`; metal avg `-0.0116` n `21`; unknown avg `1.6821` n `1250`
- 4h: commodity avg `0.016` n `13`; crypto_alt avg `0.1822` n `240`; crypto_major avg `0.0571` n `8`; equity avg `-0.0892` n `169`; fx avg `0.0079` n `6`; index avg `-0.0144` n `27`; metal avg `-0.0199` n `21`; unknown avg `4.9021` n `1174`
- 24h: commodity avg `-0.0296` n `13`; crypto_alt avg `-0.1038` n `240`; crypto_major avg `0.4522` n `8`; equity avg `0.3061` n `169`; fx avg `0.0146` n `6`; index avg `-0.0113` n `27`; metal avg `0.0003` n `21`; unknown avg `109.5546` n `1101`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1599`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1349`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1201`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1108`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1043`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0942`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
