# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T22:22:28.327373+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.47` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0003` n `13`; crypto_alt avg `-0.0213` n `240`; crypto_major avg `-0.0544` n `8`; equity avg `-0.0465` n `169`; fx avg `0.001` n `6`; index avg `-0.0002` n `27`; metal avg `-0.0019` n `21`; unknown avg `0.0449` n `1272`
- 1h: commodity avg `-0.0106` n `13`; crypto_alt avg `-0.3164` n `240`; crypto_major avg `-0.2545` n `8`; equity avg `-0.082` n `169`; fx avg `-0.0008` n `6`; index avg `-0.002` n `27`; metal avg `0.0266` n `21`; unknown avg `41.2026` n `1242`
- 4h: commodity avg `0.0072` n `13`; crypto_alt avg `-0.8878` n `240`; crypto_major avg `-0.4572` n `8`; equity avg `0.1179` n `169`; fx avg `0.0014` n `6`; index avg `0.0279` n `27`; metal avg `-0.0277` n `21`; unknown avg `1.8156` n `1197`
- 24h: commodity avg `0.2787` n `13`; crypto_alt avg `0.395` n `240`; crypto_major avg `0.0895` n `8`; equity avg `0.507` n `169`; fx avg `0.1185` n `6`; index avg `0.1375` n `27`; metal avg `-0.2316` n `21`; unknown avg `2.9373` n `1130`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1414`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.134`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1016`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0901`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0898`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
