# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T00:22:48.283016+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0115` n `13`; crypto_alt avg `-0.155` n `240`; crypto_major avg `-0.0276` n `8`; equity avg `-0.0501` n `196`; fx avg `0.0055` n `6`; index avg `-0.0061` n `27`; metal avg `-0.021` n `21`; unknown avg `-0.0867` n `1366`
- 1h: commodity avg `-0.0216` n `13`; crypto_alt avg `-0.0544` n `240`; crypto_major avg `0.0513` n `8`; equity avg `-0.218` n `196`; fx avg `-0.0319` n `6`; index avg `-0.0465` n `27`; metal avg `-0.0684` n `21`; unknown avg `-0.1527` n `1336`
- 4h: commodity avg `-0.0926` n `13`; crypto_alt avg `0.185` n `240`; crypto_major avg `0.1954` n `8`; equity avg `0.3522` n `196`; fx avg `-0.0488` n `6`; index avg `0.0447` n `27`; metal avg `0.0491` n `21`; unknown avg `47.361` n `1162`
- 24h: commodity avg `-0.7616` n `13`; crypto_alt avg `0.051` n `240`; crypto_major avg `-0.5871` n `8`; equity avg `1.3216` n `196`; fx avg `-0.1189` n `6`; index avg `0.0965` n `27`; metal avg `0.286` n `21`; unknown avg `1.7177` n `1102`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1391`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1038`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
