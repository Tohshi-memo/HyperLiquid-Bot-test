# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T23:22:24.050916+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0651` n `13`; crypto_alt avg `-0.1787` n `240`; crypto_major avg `-0.064` n `8`; equity avg `-0.0466` n `212`; fx avg `0.0` n `6`; index avg `-0.0041` n `27`; metal avg `-0.0131` n `21`; unknown avg `-0.0669` n `1556`
- 1h: commodity avg `0.0866` n `13`; crypto_alt avg `-0.1514` n `240`; crypto_major avg `-0.1576` n `8`; equity avg `-0.0875` n `212`; fx avg `0.0035` n `6`; index avg `-0.0083` n `27`; metal avg `-0.0216` n `21`; unknown avg `2.0424` n `1512`
- 4h: commodity avg `0.3513` n `13`; crypto_alt avg `-0.2025` n `240`; crypto_major avg `0.3681` n `8`; equity avg `-0.0036` n `212`; fx avg `-0.0063` n `6`; index avg `-0.0005` n `27`; metal avg `0.0159` n `21`; unknown avg `157.1261` n `1274`
- 24h: commodity avg `1.9058` n `13`; crypto_alt avg `-2.0` n `240`; crypto_major avg `-0.9773` n `8`; equity avg `-1.3049` n `212`; fx avg `-0.0374` n `6`; index avg `-0.1805` n `27`; metal avg `-0.1799` n `21`; unknown avg `160.0855` n `1025`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2368`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1687`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1531`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1487`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1431`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1282`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1222`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1202`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1056`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1031`, n `668`, weak_sample_signal
