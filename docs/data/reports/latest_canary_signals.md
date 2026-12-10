# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T07:07:32.485832+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0231` n `13`; crypto_alt avg `0.207` n `240`; crypto_major avg `0.2609` n `8`; equity avg `0.2624` n `169`; fx avg `-0.0098` n `6`; index avg `0.0142` n `27`; metal avg `0.0239` n `21`; unknown avg `0.3331` n `1218`
- 1h: commodity avg `-0.0763` n `13`; crypto_alt avg `0.3662` n `240`; crypto_major avg `0.3359` n `8`; equity avg `0.3493` n `169`; fx avg `-0.0155` n `6`; index avg `0.038` n `27`; metal avg `0.0241` n `21`; unknown avg `0.3133` n `1216`
- 4h: commodity avg `-0.0273` n `13`; crypto_alt avg `1.0957` n `240`; crypto_major avg `0.4172` n `8`; equity avg `0.1369` n `169`; fx avg `0.0031` n `6`; index avg `0.0193` n `27`; metal avg `0.0345` n `21`; unknown avg `0.0198` n `1184`
- 24h: commodity avg `-0.2891` n `13`; crypto_alt avg `2.4971` n `240`; crypto_major avg `2.8278` n `8`; equity avg `2.6338` n `169`; fx avg `0.0496` n `6`; index avg `0.1683` n `27`; metal avg `0.1858` n `21`; unknown avg `152.317` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1395`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1168`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.106`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0952`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0914`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.058`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0578`, n `668`, weak_sample_signal
