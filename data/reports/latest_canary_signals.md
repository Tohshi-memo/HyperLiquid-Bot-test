# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T13:52:27.162064+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0059` n `13`; crypto_alt avg `0.0958` n `240`; crypto_major avg `-0.021` n `8`; equity avg `-0.01` n `212`; fx avg `-0.0007` n `6`; index avg `-0.0008` n `27`; metal avg `-0.0004` n `21`; unknown avg `0.906` n `1503`
- 1h: commodity avg `-0.0548` n `13`; crypto_alt avg `0.4618` n `240`; crypto_major avg `0.6017` n `8`; equity avg `0.0526` n `212`; fx avg `-0.0046` n `6`; index avg `0.0052` n `27`; metal avg `-0.0075` n `21`; unknown avg `0.4588` n `1483`
- 4h: commodity avg `-0.0819` n `13`; crypto_alt avg `1.2079` n `240`; crypto_major avg `0.6001` n `8`; equity avg `0.0481` n `212`; fx avg `-0.0065` n `6`; index avg `0.009` n `27`; metal avg `-0.0084` n `21`; unknown avg `0.5077` n `1463`
- 24h: commodity avg `0.2014` n `13`; crypto_alt avg `-0.3174` n `240`; crypto_major avg `-1.1928` n `8`; equity avg `-0.4609` n `212`; fx avg `-0.0125` n `6`; index avg `-0.0603` n `27`; metal avg `-0.0859` n `21`; unknown avg `-0.0662` n `1058`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1509`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1448`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.136`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1348`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1342`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1261`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1229`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.116`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
