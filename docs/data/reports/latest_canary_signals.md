# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T03:52:46.870131+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.12` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0442` n `13`; crypto_alt avg `-0.068` n `240`; crypto_major avg `-0.057` n `8`; equity avg `-0.1082` n `212`; fx avg `0.0026` n `6`; index avg `-0.0085` n `27`; metal avg `-0.0025` n `21`; unknown avg `-0.1296` n `1505`
- 1h: commodity avg `-0.0895` n `13`; crypto_alt avg `0.1039` n `240`; crypto_major avg `0.2261` n `8`; equity avg `-0.2122` n `212`; fx avg `0.0044` n `6`; index avg `-0.021` n `27`; metal avg `0.0055` n `21`; unknown avg `1.4399` n `1483`
- 4h: commodity avg `0.2866` n `13`; crypto_alt avg `-1.5949` n `240`; crypto_major avg `-0.579` n `8`; equity avg `-0.4239` n `212`; fx avg `-0.0159` n `6`; index avg `-0.0467` n `27`; metal avg `-0.1498` n `21`; unknown avg `5.0196` n `1447`
- 24h: commodity avg `1.074` n `13`; crypto_alt avg `-3.5067` n `240`; crypto_major avg `-2.8659` n `8`; equity avg `-1.2852` n `212`; fx avg `-0.0485` n `6`; index avg `-0.1866` n `27`; metal avg `-0.2074` n `21`; unknown avg `1.5381` n `1121`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1651`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1364`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1354`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1341`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1307`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1278`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1161`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1139`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1135`, n `668`, weak_sample_signal
