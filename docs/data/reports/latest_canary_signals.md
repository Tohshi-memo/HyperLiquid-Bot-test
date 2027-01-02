# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T13:52:48.415337+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.86` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0539` n `13`; crypto_alt avg `0.0749` n `240`; crypto_major avg `-0.1497` n `8`; equity avg `-0.1449` n `212`; fx avg `-0.01` n `6`; index avg `-0.024` n `27`; metal avg `-0.0116` n `21`; unknown avg `1.2879` n `1556`
- 1h: commodity avg `-0.0222` n `13`; crypto_alt avg `0.153` n `240`; crypto_major avg `0.0583` n `8`; equity avg `0.0094` n `212`; fx avg `-0.0209` n `6`; index avg `0.0009` n `27`; metal avg `0.0233` n `21`; unknown avg `2.209` n `1530`
- 4h: commodity avg `0.5983` n `13`; crypto_alt avg `0.2926` n `240`; crypto_major avg `0.1507` n `8`; equity avg `0.0354` n `212`; fx avg `-0.0119` n `6`; index avg `0.0031` n `27`; metal avg `0.0596` n `21`; unknown avg `9.5372` n `1499`
- 24h: commodity avg `2.9672` n `13`; crypto_alt avg `-5.3055` n `240`; crypto_major avg `-4.667` n `8`; equity avg `-2.2501` n `212`; fx avg `-0.0405` n `6`; index avg `-0.3242` n `27`; metal avg `-0.1414` n `21`; unknown avg `306.8293` n `1059`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3283`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1987`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1937`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1853`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1711`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1433`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1386`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1267`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1069`, n `668`, weak_sample_signal
