# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T04:37:26.755928+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1509` n `13`; crypto_alt avg `-0.0682` n `240`; crypto_major avg `-0.0144` n `8`; equity avg `0.0775` n `169`; fx avg `0.0011` n `6`; index avg `0.0043` n `27`; metal avg `-0.0091` n `21`; unknown avg `0.4665` n `1275`
- 1h: commodity avg `0.1851` n `13`; crypto_alt avg `-0.1589` n `240`; crypto_major avg `-0.4772` n `8`; equity avg `-0.2365` n `169`; fx avg `0.0082` n `6`; index avg `-0.0492` n `27`; metal avg `0.0308` n `21`; unknown avg `0.9037` n `1241`
- 4h: commodity avg `0.0693` n `13`; crypto_alt avg `-0.2346` n `240`; crypto_major avg `-0.8329` n `8`; equity avg `-0.5911` n `169`; fx avg `0.1368` n `6`; index avg `-0.1467` n `27`; metal avg `0.2155` n `21`; unknown avg `1.2442` n `1241`
- 24h: commodity avg `-0.3338` n `13`; crypto_alt avg `-4.2172` n `240`; crypto_major avg `-4.0692` n `8`; equity avg `-1.7474` n `169`; fx avg `0.0498` n `6`; index avg `-0.2636` n `27`; metal avg `-0.3072` n `21`; unknown avg `257.3277` n `975`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1429`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1232`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1209`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1191`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1104`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1056`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.102`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1016`, n `668`, weak_sample_signal
