# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T09:22:29.184486+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0813` n `13`; crypto_alt avg `-0.1731` n `239`; crypto_major avg `-0.2711` n `8`; equity avg `-0.0081` n `168`; fx avg `0.0024` n `6`; index avg `-0.0105` n `27`; metal avg `0.0082` n `21`; unknown avg `0.2945` n `1265`
- 1h: commodity avg `-0.1941` n `13`; crypto_alt avg `0.1833` n `239`; crypto_major avg `0.3182` n `8`; equity avg `0.176` n `168`; fx avg `0.0083` n `6`; index avg `0.0005` n `27`; metal avg `0.0934` n `21`; unknown avg `2.3411` n `1257`
- 4h: commodity avg `-0.0618` n `13`; crypto_alt avg `-0.0139` n `239`; crypto_major avg `-0.0729` n `8`; equity avg `0.0514` n `168`; fx avg `0.0893` n `6`; index avg `-0.0274` n `27`; metal avg `0.2517` n `21`; unknown avg `170.3038` n `1221`
- 24h: commodity avg `-0.2618` n `13`; crypto_alt avg `2.6449` n `239`; crypto_major avg `2.4302` n `8`; equity avg `1.7403` n `168`; fx avg `-0.0289` n `6`; index avg `0.1384` n `27`; metal avg `-0.0117` n `21`; unknown avg `47.2112` n `1069`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0612`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0569`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0565`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0447`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0444`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0437`, n `668`, weak_sample_signal
