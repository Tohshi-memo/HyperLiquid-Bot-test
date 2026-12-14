# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T15:22:28.117827+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.038` n `13`; crypto_alt avg `-0.236` n `240`; crypto_major avg `-0.082` n `8`; equity avg `0.078` n `169`; fx avg `-0.0124` n `6`; index avg `0.0059` n `27`; metal avg `-0.0559` n `21`; unknown avg `0.1054` n `1279`
- 1h: commodity avg `0.1437` n `13`; crypto_alt avg `0.1831` n `240`; crypto_major avg `0.329` n `8`; equity avg `1.5471` n `169`; fx avg `-0.0593` n `6`; index avg `0.1338` n `27`; metal avg `-0.1858` n `21`; unknown avg `0.823` n `1265`
- 4h: commodity avg `-0.1071` n `13`; crypto_alt avg `0.1079` n `240`; crypto_major avg `0.6246` n `8`; equity avg `1.4021` n `169`; fx avg `-0.0879` n `6`; index avg `0.1524` n `27`; metal avg `-0.0101` n `21`; unknown avg `0.8842` n `1251`
- 24h: commodity avg `0.0433` n `13`; crypto_alt avg `-0.2921` n `240`; crypto_major avg `-0.3903` n `8`; equity avg `0.4763` n `169`; fx avg `-0.0952` n `6`; index avg `0.0803` n `27`; metal avg `-0.6148` n `21`; unknown avg `1.5117` n `1017`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1647`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1194`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1041`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1027`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1001`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
