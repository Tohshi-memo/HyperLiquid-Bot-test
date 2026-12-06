# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T21:07:27.033166+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0117` n `13`; crypto_alt avg `-0.1643` n `240`; crypto_major avg `-0.2839` n `8`; equity avg `-0.2949` n `169`; fx avg `0.0026` n `6`; index avg `-0.041` n `27`; metal avg `-0.0146` n `21`; unknown avg `3.8679` n `1235`
- 1h: commodity avg `0.0189` n `13`; crypto_alt avg `0.0579` n `240`; crypto_major avg `-0.2408` n `8`; equity avg `-0.5906` n `169`; fx avg `-0.013` n `6`; index avg `-0.075` n `27`; metal avg `-0.0374` n `21`; unknown avg `1.0562` n `1233`
- 4h: commodity avg `-0.0099` n `13`; crypto_alt avg `-0.2402` n `240`; crypto_major avg `-0.1914` n `8`; equity avg `-0.1777` n `169`; fx avg `0.0139` n `6`; index avg `-0.0418` n `27`; metal avg `0.0018` n `21`; unknown avg `49.933` n `1197`
- 24h: commodity avg `0.1212` n `13`; crypto_alt avg `5.8137` n `240`; crypto_major avg `7.2818` n `8`; equity avg `1.7124` n `169`; fx avg `0.0594` n `6`; index avg `0.1032` n `27`; metal avg `0.1439` n `21`; unknown avg `289.069` n `1067`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1469`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1459`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1293`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.103`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1023`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0953`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0764`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0764`, n `668`, weak_sample_signal
