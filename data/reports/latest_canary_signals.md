# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T01:07:37.575020+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.017` n `13`; crypto_alt avg `0.148` n `239`; crypto_major avg `0.0134` n `8`; equity avg `0.3375` n `168`; fx avg `0.0041` n `6`; index avg `0.0569` n `27`; metal avg `0.0753` n `21`; unknown avg `0.8361` n `1253`
- 1h: commodity avg `0.0103` n `13`; crypto_alt avg `-0.0219` n `239`; crypto_major avg `-0.1052` n `8`; equity avg `-0.0261` n `168`; fx avg `-0.0014` n `6`; index avg `-0.0197` n `27`; metal avg `0.0407` n `21`; unknown avg `1.019` n `1221`
- 4h: commodity avg `0.0044` n `13`; crypto_alt avg `1.0868` n `239`; crypto_major avg `1.2391` n `8`; equity avg `0.6251` n `168`; fx avg `0.0049` n `6`; index avg `0.082` n `27`; metal avg `-0.0192` n `21`; unknown avg `12.3802` n `1183`
- 24h: commodity avg `-0.1729` n `13`; crypto_alt avg `1.2887` n `239`; crypto_major avg `0.7049` n `8`; equity avg `2.0847` n `168`; fx avg `-0.2605` n `6`; index avg `0.2429` n `27`; metal avg `-0.6143` n `21`; unknown avg `124.0695` n `1055`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0608`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0568`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0505`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `-0.046`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0444`, n `668`, weak_sample_signal
