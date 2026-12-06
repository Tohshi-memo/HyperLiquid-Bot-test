# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T16:37:28.750458+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0093` n `13`; crypto_alt avg `-0.0847` n `240`; crypto_major avg `-0.1041` n `8`; equity avg `-0.0759` n `169`; fx avg `0.0` n `6`; index avg `-0.0137` n `27`; metal avg `-0.0015` n `21`; unknown avg `55.3458` n `1271`
- 1h: commodity avg `0.0052` n `13`; crypto_alt avg `0.4692` n `240`; crypto_major avg `0.5115` n `8`; equity avg `0.0519` n `169`; fx avg `-0.0005` n `6`; index avg `0.0392` n `27`; metal avg `0.0242` n `21`; unknown avg `41.2944` n `1247`
- 4h: commodity avg `0.0678` n `13`; crypto_alt avg `1.043` n `240`; crypto_major avg `0.7442` n `8`; equity avg `0.7817` n `169`; fx avg `0.0113` n `6`; index avg `0.1528` n `27`; metal avg `0.0777` n `21`; unknown avg `28.6898` n `1245`
- 24h: commodity avg `0.197` n `13`; crypto_alt avg `9.9565` n `240`; crypto_major avg `11.1401` n `8`; equity avg `2.5742` n `169`; fx avg `0.0413` n `6`; index avg `0.2097` n `27`; metal avg `0.1785` n `21`; unknown avg `87.6338` n `1081`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1521`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1321`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1208`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.107`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0989`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0721`, n `668`, weak_sample_signal
