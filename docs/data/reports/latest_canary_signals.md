# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T23:37:30.726410+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.03` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0231` n `13`; crypto_alt avg `-0.091` n `240`; crypto_major avg `-0.0493` n `8`; equity avg `-0.2118` n `169`; fx avg `-0.0126` n `6`; index avg `-0.0203` n `27`; metal avg `-0.0491` n `21`; unknown avg `0.1294` n `1272`
- 1h: commodity avg `-0.0516` n `13`; crypto_alt avg `0.0248` n `240`; crypto_major avg `0.0528` n `8`; equity avg `-0.5132` n `169`; fx avg `0.0003` n `6`; index avg `-0.0471` n `27`; metal avg `-0.0986` n `21`; unknown avg `0.6409` n `1208`
- 4h: commodity avg `-0.1117` n `13`; crypto_alt avg `-0.2545` n `240`; crypto_major avg `-0.1558` n `8`; equity avg `-0.4215` n `169`; fx avg `-0.0132` n `6`; index avg `-0.0377` n `27`; metal avg `-0.1518` n `21`; unknown avg `6.69` n `1143`
- 24h: commodity avg `0.2853` n `13`; crypto_alt avg `0.6452` n `240`; crypto_major avg `0.1842` n `8`; equity avg `0.3656` n `169`; fx avg `0.1287` n `6`; index avg `0.1233` n `27`; metal avg `-0.3446` n `21`; unknown avg `0.5111` n `1082`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1489`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1221`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1037`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0901`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
