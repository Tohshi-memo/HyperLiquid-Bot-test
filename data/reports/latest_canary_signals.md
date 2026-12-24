# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T15:37:53.503307+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0493` n `13`; crypto_alt avg `-0.0545` n `240`; crypto_major avg `-0.1342` n `8`; equity avg `0.0026` n `198`; fx avg `-0.0168` n `6`; index avg `0.0007` n `27`; metal avg `-0.0792` n `21`; unknown avg `-0.2853` n `1366`
- 1h: commodity avg `0.0732` n `13`; crypto_alt avg `0.6451` n `240`; crypto_major avg `1.1889` n `8`; equity avg `0.2414` n `198`; fx avg `0.0242` n `6`; index avg `0.0241` n `27`; metal avg `0.0498` n `21`; unknown avg `3.8309` n `1346`
- 4h: commodity avg `-0.1459` n `13`; crypto_alt avg `1.0317` n `240`; crypto_major avg `1.2612` n `8`; equity avg `0.4277` n `198`; fx avg `0.0683` n `6`; index avg `0.0558` n `27`; metal avg `-0.0122` n `21`; unknown avg `5.4229` n `1330`
- 24h: commodity avg `-0.3485` n `13`; crypto_alt avg `3.9592` n `240`; crypto_major avg `5.0211` n `8`; equity avg `2.7661` n `197`; fx avg `0.0821` n `6`; index avg `0.2043` n `27`; metal avg `0.7669` n `21`; unknown avg `28.1527` n `1073`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1286`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1239`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0764`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0731`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
