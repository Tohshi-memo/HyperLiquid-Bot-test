# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T08:52:28.862921+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0097` n `13`; crypto_alt avg `-0.0361` n `240`; crypto_major avg `-0.0154` n `8`; equity avg `-0.0156` n `212`; fx avg `-0.0001` n `6`; index avg `0.0021` n `27`; metal avg `0.0012` n `21`; unknown avg `-0.1442` n `1505`
- 1h: commodity avg `-0.0097` n `13`; crypto_alt avg `-0.1761` n `240`; crypto_major avg `0.048` n `8`; equity avg `-0.0547` n `212`; fx avg `0.0056` n `6`; index avg `-0.009` n `27`; metal avg `0.0036` n `21`; unknown avg `0.2313` n `1419`
- 4h: commodity avg `-0.0016` n `13`; crypto_alt avg `0.3902` n `240`; crypto_major avg `0.3901` n `8`; equity avg `-0.0164` n `212`; fx avg `-0.0062` n `6`; index avg `0.0075` n `27`; metal avg `0.0038` n `21`; unknown avg `115.3364` n `1393`
- 24h: commodity avg `0.1971` n `13`; crypto_alt avg `-1.751` n `240`; crypto_major avg `-1.7839` n `8`; equity avg `-0.5511` n `212`; fx avg `-0.0134` n `6`; index avg `-0.0485` n `27`; metal avg `0.1901` n `21`; unknown avg `-0.0254` n `1042`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1479`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1345`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.134`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1311`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1297`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1284`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1161`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.097`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
