# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T05:07:27.197726+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0297` n `13`; crypto_alt avg `0.1341` n `240`; crypto_major avg `0.0369` n `8`; equity avg `0.006` n `169`; fx avg `-0.024` n `6`; index avg `0.0081` n `27`; metal avg `0.0292` n `21`; unknown avg `0.0533` n `1261`
- 1h: commodity avg `0.052` n `13`; crypto_alt avg `0.1839` n `240`; crypto_major avg `-0.008` n `8`; equity avg `-0.1624` n `169`; fx avg `0.0226` n `6`; index avg `-0.0268` n `27`; metal avg `-0.0137` n `21`; unknown avg `-0.032` n `1257`
- 4h: commodity avg `0.1314` n `13`; crypto_alt avg `0.6581` n `240`; crypto_major avg `-0.2428` n `8`; equity avg `-0.9502` n `169`; fx avg `0.0296` n `6`; index avg `-0.089` n `27`; metal avg `-0.3816` n `21`; unknown avg `3.2419` n `1239`
- 24h: commodity avg `0.2533` n `13`; crypto_alt avg `-0.0874` n `240`; crypto_major avg `-0.9911` n `8`; equity avg `-0.8637` n `169`; fx avg `-0.0263` n `6`; index avg `-0.0283` n `27`; metal avg `-0.3278` n `21`; unknown avg `193.4001` n `1036`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1595`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1313`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1028`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0881`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
