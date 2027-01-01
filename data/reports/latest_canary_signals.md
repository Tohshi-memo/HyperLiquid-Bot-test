# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T16:37:52.072775+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0064` n `13`; crypto_alt avg `-0.0971` n `240`; crypto_major avg `-0.1473` n `8`; equity avg `-0.0746` n `212`; fx avg `0.0016` n `6`; index avg `-0.0032` n `27`; metal avg `-0.0135` n `21`; unknown avg `5.5015` n `1505`
- 1h: commodity avg `0.0019` n `13`; crypto_alt avg `0.2918` n `240`; crypto_major avg `0.1906` n `8`; equity avg `-0.0619` n `212`; fx avg `0.0086` n `6`; index avg `0.0045` n `27`; metal avg `0.0276` n `21`; unknown avg `9.1412` n `1463`
- 4h: commodity avg `-0.0364` n `13`; crypto_alt avg `0.1899` n `240`; crypto_major avg `-0.0061` n `8`; equity avg `-0.1351` n `212`; fx avg `0.0174` n `6`; index avg `-0.038` n `27`; metal avg `0.0077` n `21`; unknown avg `5.8029` n `1463`
- 24h: commodity avg `-0.0798` n `13`; crypto_alt avg `2.3227` n `240`; crypto_major avg `1.3994` n `8`; equity avg `0.4184` n `212`; fx avg `0.0316` n `6`; index avg `0.0064` n `27`; metal avg `-0.0838` n `21`; unknown avg `0.3216` n `1058`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.148`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1455`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1385`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1378`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1282`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1254`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1226`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0933`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0921`, n `668`, weak_sample_signal
