# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T21:37:27.084466+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.011` n `13`; crypto_alt avg `0.0327` n `240`; crypto_major avg `-0.0013` n `8`; equity avg `0.0391` n `169`; fx avg `-0.0096` n `6`; index avg `0.0013` n `27`; metal avg `0.0006` n `21`; unknown avg `2.2276` n `1271`
- 1h: commodity avg `0.0297` n `13`; crypto_alt avg `-0.2543` n `240`; crypto_major avg `-0.2924` n `8`; equity avg `-0.2214` n `169`; fx avg `-0.025` n `6`; index avg `-0.0353` n `27`; metal avg `-0.0242` n `21`; unknown avg `292.3039` n `1245`
- 4h: commodity avg `0.0062` n `13`; crypto_alt avg `0.263` n `240`; crypto_major avg `0.4489` n `8`; equity avg `-0.0268` n `169`; fx avg `-0.012` n `6`; index avg `-0.0226` n `27`; metal avg `-0.0008` n `21`; unknown avg `8.2951` n `1203`
- 24h: commodity avg `0.0916` n `13`; crypto_alt avg `4.244` n `240`; crypto_major avg `6.0681` n `8`; equity avg `1.5311` n `169`; fx avg `-0.0051` n `6`; index avg `0.0991` n `27`; metal avg `0.1299` n `21`; unknown avg `77.0938` n `1065`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1565`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1526`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1377`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1039`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1006`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0943`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
