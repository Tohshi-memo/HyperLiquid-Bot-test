# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T19:07:26.467729+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0093` n `13`; crypto_alt avg `-0.2017` n `240`; crypto_major avg `-0.2345` n `8`; equity avg `0.004` n `212`; fx avg `0.0066` n `6`; index avg `0.0011` n `27`; metal avg `0.0122` n `21`; unknown avg `10.8582` n `1481`
- 1h: commodity avg `-0.0092` n `13`; crypto_alt avg `-0.4665` n `240`; crypto_major avg `-0.4044` n `8`; equity avg `-0.0075` n `212`; fx avg `0.0052` n `6`; index avg `-0.0016` n `27`; metal avg `0.0454` n `21`; unknown avg `10.0056` n `1439`
- 4h: commodity avg `0.1774` n `13`; crypto_alt avg `0.0728` n `240`; crypto_major avg `0.2452` n `8`; equity avg `0.013` n `212`; fx avg `0.0094` n `6`; index avg `0.0049` n `27`; metal avg `0.0571` n `21`; unknown avg `12.4757` n `1409`
- 24h: commodity avg `0.0787` n `13`; crypto_alt avg `1.861` n `240`; crypto_major avg `1.2671` n `8`; equity avg `0.5356` n `212`; fx avg `0.0393` n `6`; index avg `0.0471` n `27`; metal avg `-0.0602` n `21`; unknown avg `0.277` n `1052`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1428`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1424`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1423`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1327`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1252`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1231`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0929`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.091`, n `668`, weak_sample_signal
