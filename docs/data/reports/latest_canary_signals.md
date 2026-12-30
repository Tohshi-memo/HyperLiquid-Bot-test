# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T03:22:35.157016+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0568` n `13`; crypto_alt avg `-0.011` n `240`; crypto_major avg `-0.0018` n `8`; equity avg `0.0677` n `206`; fx avg `-0.0025` n `6`; index avg `0.0077` n `27`; metal avg `-0.0286` n `21`; unknown avg `-0.1339` n `1508`
- 1h: commodity avg `0.0515` n `13`; crypto_alt avg `0.167` n `240`; crypto_major avg `0.0044` n `8`; equity avg `0.0249` n `206`; fx avg `-0.0026` n `6`; index avg `0.0051` n `27`; metal avg `0.0192` n `21`; unknown avg `3.6241` n `1482`
- 4h: commodity avg `-0.0878` n `13`; crypto_alt avg `0.2728` n `240`; crypto_major avg `0.17` n `8`; equity avg `0.2771` n `206`; fx avg `0.0638` n `6`; index avg `0.0526` n `27`; metal avg `0.0354` n `21`; unknown avg `2.1165` n `1458`
- 24h: commodity avg `-0.5609` n `13`; crypto_alt avg `-0.7074` n `240`; crypto_major avg `-2.1979` n `8`; equity avg `-1.4316` n `206`; fx avg `-0.1045` n `6`; index avg `-0.0931` n `27`; metal avg `-0.4447` n `21`; unknown avg `2.2969` n `1094`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1484`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1367`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1301`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1212`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1019`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
