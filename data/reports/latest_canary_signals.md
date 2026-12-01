# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T13:37:26.871537+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1497` n `13`; crypto_alt avg `-0.0414` n `239`; crypto_major avg `-0.1343` n `8`; equity avg `-0.124` n `168`; fx avg `-0.0219` n `6`; index avg `-0.0137` n `27`; metal avg `-0.0914` n `21`; unknown avg `4.7926` n `1267`
- 1h: commodity avg `0.389` n `13`; crypto_alt avg `-0.3633` n `239`; crypto_major avg `-0.6519` n `8`; equity avg `-0.6737` n `168`; fx avg `-0.051` n `6`; index avg `-0.0527` n `27`; metal avg `-0.1429` n `21`; unknown avg `1.6702` n `1263`
- 4h: commodity avg `0.5341` n `13`; crypto_alt avg `-0.3079` n `239`; crypto_major avg `-0.5549` n `8`; equity avg `0.5108` n `168`; fx avg `-0.0441` n `6`; index avg `0.0261` n `27`; metal avg `-0.0449` n `21`; unknown avg `-0.0147` n `1255`
- 24h: commodity avg `0.3404` n `13`; crypto_alt avg `2.7683` n `239`; crypto_major avg `2.5947` n `8`; equity avg `3.2238` n `168`; fx avg `0.0119` n `6`; index avg `0.2386` n `27`; metal avg `0.2599` n `21`; unknown avg `129.2487` n `1119`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0866`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.072`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0644`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0601`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0587`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0525`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0476`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0471`, n `668`, weak_sample_signal
