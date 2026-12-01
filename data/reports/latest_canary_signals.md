# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T09:37:37.623444+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0699` n `13`; crypto_alt avg `0.3596` n `239`; crypto_major avg `0.4307` n `8`; equity avg `0.2488` n `168`; fx avg `0.007` n `6`; index avg `0.0208` n `27`; metal avg `0.0259` n `21`; unknown avg `158.0226` n `1265`
- 1h: commodity avg `-0.1267` n `13`; crypto_alt avg `0.5156` n `239`; crypto_major avg `0.5944` n `8`; equity avg `0.4552` n `168`; fx avg `0.0019` n `6`; index avg `0.0289` n `27`; metal avg `0.0948` n `21`; unknown avg `2.2105` n `1255`
- 4h: commodity avg `0.0198` n `13`; crypto_alt avg `0.3677` n `239`; crypto_major avg `0.4874` n `8`; equity avg `0.3596` n `168`; fx avg `0.1007` n `6`; index avg `0.0143` n `27`; metal avg `0.2847` n `21`; unknown avg `2.366` n `1217`
- 24h: commodity avg `-0.2821` n `13`; crypto_alt avg `3.0832` n `239`; crypto_major avg `2.8736` n `8`; equity avg `2.2083` n `168`; fx avg `-0.0434` n `6`; index avg `0.1743` n `27`; metal avg `0.0461` n `21`; unknown avg `0.3155` n `1065`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0942`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0652`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0594`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0585`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0456`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.045`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0448`, n `668`, weak_sample_signal
