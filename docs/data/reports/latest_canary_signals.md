# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T22:37:25.130316+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.1124` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0267` n `13`; crypto_alt avg `-0.373` n `240`; crypto_major avg `-0.6733` n `8`; equity avg `-0.0932` n `169`; fx avg `-0.0115` n `6`; index avg `-0.0008` n `27`; metal avg `-0.0188` n `21`; unknown avg `127.3221` n `1267`
- 1h: commodity avg `-0.0111` n `13`; crypto_alt avg `-0.6869` n `240`; crypto_major avg `-1.1259` n `8`; equity avg `-0.2571` n `169`; fx avg `-0.0479` n `6`; index avg `-0.0135` n `27`; metal avg `-0.0151` n `21`; unknown avg `182.1445` n `1239`
- 4h: commodity avg `0.0066` n `13`; crypto_alt avg `-0.5701` n `240`; crypto_major avg `-0.5548` n `8`; equity avg `-0.4979` n `169`; fx avg `-0.0634` n `6`; index avg `-0.0553` n `27`; metal avg `-0.019` n `21`; unknown avg `211.0767` n `1191`
- 24h: commodity avg `0.0851` n `13`; crypto_alt avg `3.7798` n `240`; crypto_major avg `5.5529` n `8`; equity avg `1.2926` n `169`; fx avg `-0.0501` n `6`; index avg `0.0839` n `27`; metal avg `0.1223` n `21`; unknown avg `78.3742` n `1053`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1643`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1452`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1309`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1169`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1029`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0937`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.088`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
