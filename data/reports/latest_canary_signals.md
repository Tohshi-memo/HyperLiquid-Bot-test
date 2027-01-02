# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T11:22:27.164944+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.79` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0147` n `13`; crypto_alt avg `0.0457` n `240`; crypto_major avg `0.0412` n `8`; equity avg `0.0324` n `212`; fx avg `0.0032` n `6`; index avg `-0.0056` n `27`; metal avg `0.0301` n `21`; unknown avg `0.0188` n `1546`
- 1h: commodity avg `0.1023` n `13`; crypto_alt avg `0.3389` n `240`; crypto_major avg `0.1356` n `8`; equity avg `0.0871` n `212`; fx avg `0.0067` n `6`; index avg `0.0053` n `27`; metal avg `0.0311` n `21`; unknown avg `0.0772` n `1521`
- 4h: commodity avg `0.908` n `13`; crypto_alt avg `0.0692` n `240`; crypto_major avg `0.2353` n `8`; equity avg `-0.121` n `212`; fx avg `-0.0085` n `6`; index avg `-0.0304` n `27`; metal avg `0.0256` n `21`; unknown avg `4.551` n `1359`
- 24h: commodity avg `2.6647` n `13`; crypto_alt avg `-4.6612` n `240`; crypto_major avg `-4.0679` n `8`; equity avg `-2.1253` n `212`; fx avg `-0.0241` n `6`; index avg `-0.3199` n `27`; metal avg `-0.1905` n `21`; unknown avg `1.879` n `1055`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3198`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1799`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1743`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1627`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1622`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1461`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1414`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1278`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1153`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
