# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T06:52:29.626409+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0598` n `13`; crypto_alt avg `-0.033` n `240`; crypto_major avg `0.0986` n `8`; equity avg `0.1618` n `169`; fx avg `-0.0159` n `6`; index avg `0.0032` n `27`; metal avg `0.092` n `21`; unknown avg `39.2355` n `1270`
- 1h: commodity avg `-0.0728` n `13`; crypto_alt avg `0.032` n `240`; crypto_major avg `0.1518` n `8`; equity avg `0.1929` n `169`; fx avg `-0.031` n `6`; index avg `0.0008` n `27`; metal avg `0.1484` n `21`; unknown avg `0.3411` n `1230`
- 4h: commodity avg `-0.3197` n `13`; crypto_alt avg `0.132` n `240`; crypto_major avg `0.1589` n `8`; equity avg `0.6525` n `169`; fx avg `-0.0971` n `6`; index avg `-0.0044` n `27`; metal avg `0.2652` n `21`; unknown avg `1.7528` n `1202`
- 24h: commodity avg `-0.3581` n `13`; crypto_alt avg `-2.9452` n `240`; crypto_major avg `-3.3394` n `8`; equity avg `-3.8952` n `169`; fx avg `-0.1898` n `6`; index avg `-0.5933` n `27`; metal avg `-1.0582` n `21`; unknown avg `593.2032` n `984`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1798`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1617`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1413`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1373`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1214`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1202`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
