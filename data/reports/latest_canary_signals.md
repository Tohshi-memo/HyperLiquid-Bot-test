# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T19:22:31.155144+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.19` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.048` n `13`; crypto_alt avg `-0.0537` n `240`; crypto_major avg `-0.0621` n `8`; equity avg `0.0056` n `212`; fx avg `0.0007` n `6`; index avg `0.0172` n `27`; metal avg `-0.0056` n `21`; unknown avg `6.6369` n `1558`
- 1h: commodity avg `0.038` n `13`; crypto_alt avg `-0.4861` n `240`; crypto_major avg `-0.6969` n `8`; equity avg `-0.0287` n `212`; fx avg `0.0036` n `6`; index avg `0.0088` n `27`; metal avg `-0.0273` n `21`; unknown avg `11.4307` n `1528`
- 4h: commodity avg `-0.554` n `13`; crypto_alt avg `1.0911` n `240`; crypto_major avg `1.1122` n `8`; equity avg `0.3414` n `212`; fx avg `0.0123` n `6`; index avg `0.0388` n `27`; metal avg `0.0151` n `21`; unknown avg `13.1418` n `1444`
- 24h: commodity avg `2.2529` n `13`; crypto_alt avg `-4.4425` n `240`; crypto_major avg `-4.1904` n `8`; equity avg `-2.1921` n `212`; fx avg `-0.0546` n `6`; index avg `-0.3148` n `27`; metal avg `-0.2677` n `21`; unknown avg `158.5084` n `1045`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2179`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1739`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1491`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.137`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1364`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1255`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1225`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1012`, n `668`, weak_sample_signal
