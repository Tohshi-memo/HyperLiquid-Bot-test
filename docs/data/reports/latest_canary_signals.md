# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T19:07:29.547446+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0026` n `13`; crypto_alt avg `-0.1647` n `239`; crypto_major avg `-0.3303` n `8`; equity avg `-0.0743` n `168`; fx avg `0.0142` n `6`; index avg `-0.0093` n `27`; metal avg `0.0013` n `21`; unknown avg `1.2825` n `1253`
- 1h: commodity avg `-0.1298` n `13`; crypto_alt avg `-0.0816` n `239`; crypto_major avg `-0.3917` n `8`; equity avg `-0.2077` n `168`; fx avg `0.0178` n `6`; index avg `-0.0242` n `27`; metal avg `-0.0138` n `21`; unknown avg `0.26` n `1261`
- 4h: commodity avg `-0.3718` n `13`; crypto_alt avg `0.3517` n `239`; crypto_major avg `-0.3212` n `8`; equity avg `0.4974` n `168`; fx avg `-0.0052` n `6`; index avg `0.0508` n `27`; metal avg `-0.0449` n `21`; unknown avg `1.1526` n `1251`
- 24h: commodity avg `-0.3867` n `13`; crypto_alt avg `-1.272` n `239`; crypto_major avg `-2.1915` n `8`; equity avg `1.8766` n `168`; fx avg `-0.2385` n `6`; index avg `0.2655` n `27`; metal avg `-0.4182` n `21`; unknown avg `56.7768` n `1023`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0768`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0684`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.058`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.049`, n `668`, weak_sample_signal
