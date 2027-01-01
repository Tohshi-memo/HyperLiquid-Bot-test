# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T16:22:26.900462+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0036` n `13`; crypto_alt avg `0.3632` n `240`; crypto_major avg `0.1494` n `8`; equity avg `-0.0086` n `212`; fx avg `0.0027` n `6`; index avg `0.005` n `27`; metal avg `0.0083` n `21`; unknown avg `0.1115` n `1503`
- 1h: commodity avg `-0.0133` n `13`; crypto_alt avg `0.2886` n `240`; crypto_major avg `0.1444` n `8`; equity avg `-0.0009` n `212`; fx avg `0.0098` n `6`; index avg `-0.0018` n `27`; metal avg `0.038` n `21`; unknown avg `4.2412` n `1461`
- 4h: commodity avg `-0.0513` n `13`; crypto_alt avg `0.3791` n `240`; crypto_major avg `0.1035` n `8`; equity avg `-0.0612` n `212`; fx avg `0.0147` n `6`; index avg `-0.0372` n `27`; metal avg `0.0142` n `21`; unknown avg `4.2046` n `1461`
- 24h: commodity avg `-0.1822` n `13`; crypto_alt avg `2.1841` n `240`; crypto_major avg `1.2337` n `8`; equity avg `0.3657` n `212`; fx avg `0.0088` n `6`; index avg `-0.0002` n `27`; metal avg `-0.045` n `21`; unknown avg `0.0452` n `1058`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1471`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1464`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1376`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1375`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1291`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1245`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1226`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
