# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T17:07:24.208048+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.6` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.031` n `13`; crypto_alt avg `0.165` n `240`; crypto_major avg `0.2847` n `8`; equity avg `0.0122` n `212`; fx avg `0.002` n `6`; index avg `-0.0006` n `27`; metal avg `0.0184` n `21`; unknown avg `35.4086` n `1536`
- 1h: commodity avg `-0.2712` n `13`; crypto_alt avg `-0.3375` n `240`; crypto_major avg `-0.341` n `8`; equity avg `-0.1277` n `212`; fx avg `0.0003` n `6`; index avg `-0.018` n `27`; metal avg `-0.0354` n `21`; unknown avg `36.4307` n `1534`
- 4h: commodity avg `-0.1786` n `13`; crypto_alt avg `-0.4955` n `240`; crypto_major avg `-0.5509` n `8`; equity avg `-0.3653` n `212`; fx avg `0.0461` n `6`; index avg `-0.057` n `27`; metal avg `-0.0759` n `21`; unknown avg `2.9983` n `1510`
- 24h: commodity avg `2.7841` n `13`; crypto_alt avg `-6.0202` n `240`; crypto_major avg `-5.3371` n `8`; equity avg `-2.5543` n `212`; fx avg `-0.0582` n `6`; index avg `-0.3547` n `27`; metal avg `-0.2735` n `21`; unknown avg `2.9994` n `1053`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2724`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.187`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1723`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1617`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1556`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1499`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1446`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1214`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1139`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1006`, n `668`, weak_sample_signal
