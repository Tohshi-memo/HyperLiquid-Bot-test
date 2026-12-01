# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T09:07:53.486507+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0854` n `13`; crypto_alt avg `0.3415` n `239`; crypto_major avg `0.3381` n `8`; equity avg `0.2544` n `168`; fx avg `-0.0152` n `6`; index avg `0.0176` n `27`; metal avg `0.0306` n `21`; unknown avg `33.7671` n `1251`
- 1h: commodity avg `-0.0404` n `13`; crypto_alt avg `0.3277` n `239`; crypto_major avg `0.5063` n `8`; equity avg `0.2286` n `168`; fx avg `-0.0003` n `6`; index avg `0.0164` n `27`; metal avg `0.088` n `21`; unknown avg `2.5734` n `1253`
- 4h: commodity avg `0.0199` n `13`; crypto_alt avg `0.0844` n `239`; crypto_major avg `0.2968` n `8`; equity avg `-0.0638` n `168`; fx avg `0.0749` n `6`; index avg `-0.0269` n `27`; metal avg `0.2272` n `21`; unknown avg `2.7483` n `1217`
- 24h: commodity avg `-0.1806` n `13`; crypto_alt avg `2.7124` n `239`; crypto_major avg `2.5973` n `8`; equity avg `1.6446` n `168`; fx avg `-0.0209` n `6`; index avg `0.1466` n `27`; metal avg `-0.0146` n `21`; unknown avg `47.0034` n `1069`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1028`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0685`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0552`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0548`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0476`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0432`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0431`, n `668`, weak_sample_signal
