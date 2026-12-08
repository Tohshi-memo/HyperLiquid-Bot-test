# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T22:07:42.991313+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.08` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0026` n `13`; crypto_alt avg `-0.183` n `240`; crypto_major avg `-0.15` n `8`; equity avg `0.0035` n `169`; fx avg `0.0022` n `6`; index avg `0.0005` n `27`; metal avg `0.005` n `21`; unknown avg `2.6252` n `1252`
- 1h: commodity avg `0.0154` n `13`; crypto_alt avg `-0.3044` n `240`; crypto_major avg `-0.206` n `8`; equity avg `-0.0666` n `169`; fx avg `-0.0067` n `6`; index avg `-0.0051` n `27`; metal avg `0.0171` n `21`; unknown avg `1.1048` n `1240`
- 4h: commodity avg `0.0083` n `13`; crypto_alt avg `-0.7429` n `240`; crypto_major avg `-0.5722` n `8`; equity avg `0.0197` n `169`; fx avg `-0.0028` n `6`; index avg `0.0187` n `27`; metal avg `0.0126` n `21`; unknown avg `2.575` n `1199`
- 24h: commodity avg `0.2914` n `13`; crypto_alt avg `0.2117` n `240`; crypto_major avg `-0.1318` n `8`; equity avg `0.5625` n `169`; fx avg `0.1264` n `6`; index avg `0.145` n `27`; metal avg `-0.2373` n `21`; unknown avg `3.2091` n `1130`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1424`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1348`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0913`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0841`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
