# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T04:52:29.539088+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0123` n `13`; crypto_alt avg `-0.0735` n `239`; crypto_major avg `0.068` n `8`; equity avg `-0.0154` n `168`; fx avg `0.004` n `6`; index avg `0.0005` n `27`; metal avg `-0.0085` n `21`; unknown avg `1.0973` n `1263`
- 1h: commodity avg `0.0189` n `13`; crypto_alt avg `-0.0189` n `239`; crypto_major avg `-0.2711` n `8`; equity avg `0.1783` n `168`; fx avg `-0.019` n `6`; index avg `0.0252` n `27`; metal avg `0.0588` n `21`; unknown avg `0.5388` n `1253`
- 4h: commodity avg `0.3883` n `13`; crypto_alt avg `0.3408` n `239`; crypto_major avg `0.6743` n `8`; equity avg `0.4048` n `168`; fx avg `-0.1289` n `6`; index avg `0.0675` n `27`; metal avg `0.0817` n `21`; unknown avg `2.2582` n `1235`
- 24h: commodity avg `0.1523` n `13`; crypto_alt avg `0.8808` n `239`; crypto_major avg `2.3217` n `8`; equity avg `1.9793` n `168`; fx avg `-0.0871` n `6`; index avg `0.2678` n `27`; metal avg `0.1431` n `20`; unknown avg `185.1262` n `968`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1474`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1393`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1177`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1147`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.069`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
