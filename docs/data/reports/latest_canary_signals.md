# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T21:52:24.428250+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0135` n `13`; crypto_alt avg `-0.0794` n `240`; crypto_major avg `-0.0316` n `8`; equity avg `-0.1049` n `169`; fx avg `-0.0099` n `6`; index avg `-0.0059` n `27`; metal avg `0.0001` n `21`; unknown avg `175.658` n `1271`
- 1h: commodity avg `0.0263` n `13`; crypto_alt avg `-0.3427` n `240`; crypto_major avg `-0.2328` n `8`; equity avg `-0.313` n `169`; fx avg `-0.0228` n `6`; index avg `-0.0325` n `27`; metal avg `-0.0174` n `21`; unknown avg `1.2907` n `1241`
- 4h: commodity avg `0.016` n `13`; crypto_alt avg `0.2377` n `240`; crypto_major avg `0.6286` n `8`; equity avg `-0.166` n `169`; fx avg `-0.0218` n `6`; index avg `-0.0339` n `27`; metal avg `-0.013` n `21`; unknown avg `8.1615` n `1201`
- 24h: commodity avg `0.0938` n `13`; crypto_alt avg `4.2556` n `240`; crypto_major avg `6.0535` n `8`; equity avg `1.4541` n `169`; fx avg `-0.0361` n `6`; index avg `0.1002` n `27`; metal avg `0.1395` n `21`; unknown avg `76.7869` n `1065`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1599`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1539`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1401`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1039`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0866`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
