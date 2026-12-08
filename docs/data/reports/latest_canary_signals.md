# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T22:37:32.663019+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.61` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0078` n `13`; crypto_alt avg `0.0979` n `240`; crypto_major avg `0.2006` n `8`; equity avg `0.0894` n `169`; fx avg `-0.0147` n `6`; index avg `0.0069` n `27`; metal avg `0.0042` n `21`; unknown avg `0.5454` n `1272`
- 1h: commodity avg `0.001` n `13`; crypto_alt avg `-0.1046` n `240`; crypto_major avg `0.142` n `8`; equity avg `0.0928` n `169`; fx avg `-0.015` n `6`; index avg `0.011` n `27`; metal avg `0.0307` n `21`; unknown avg `19.5187` n `1254`
- 4h: commodity avg `0.0539` n `13`; crypto_alt avg `-0.6174` n `240`; crypto_major avg `-0.4041` n `8`; equity avg `0.2353` n `169`; fx avg `-0.012` n `6`; index avg `0.0428` n `27`; metal avg `0.0016` n `21`; unknown avg `2.0558` n `1199`
- 24h: commodity avg `0.2766` n `13`; crypto_alt avg `0.4887` n `240`; crypto_major avg `0.0782` n `8`; equity avg `0.3798` n `169`; fx avg `0.1147` n `6`; index avg `0.1271` n `27`; metal avg `-0.2431` n `21`; unknown avg `2.8858` n `1130`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1403`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1314`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1014`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0901`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0881`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
