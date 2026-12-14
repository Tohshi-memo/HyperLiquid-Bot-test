# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T07:07:34.923109+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0556` n `13`; crypto_alt avg `0.0631` n `240`; crypto_major avg `-0.0169` n `8`; equity avg `0.1449` n `169`; fx avg `0.0089` n `6`; index avg `0.0149` n `27`; metal avg `0.0429` n `21`; unknown avg `-0.0832` n `1261`
- 1h: commodity avg `-0.1113` n `13`; crypto_alt avg `-0.0548` n `240`; crypto_major avg `-0.0838` n `8`; equity avg `0.3556` n `169`; fx avg `-0.0137` n `6`; index avg `0.0352` n `27`; metal avg `0.029` n `21`; unknown avg `-0.0275` n `1257`
- 4h: commodity avg `0.0711` n `13`; crypto_alt avg `0.1645` n `240`; crypto_major avg `0.1575` n `8`; equity avg `0.1937` n `169`; fx avg `0.0405` n `6`; index avg `0.0124` n `27`; metal avg `-0.0251` n `21`; unknown avg `0.0849` n `1203`
- 24h: commodity avg `0.1929` n `13`; crypto_alt avg `-0.2597` n `240`; crypto_major avg `-0.7231` n `8`; equity avg `-0.5904` n `169`; fx avg `-0.0238` n `6`; index avg `-0.0244` n `27`; metal avg `-0.2621` n `21`; unknown avg `834.2338` n `1026`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1574`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1304`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1071`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1067`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
