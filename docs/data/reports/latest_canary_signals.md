# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T10:22:31.913344+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0344` n `13`; crypto_alt avg `0.0206` n `240`; crypto_major avg `0.1301` n `8`; equity avg `0.0624` n `169`; fx avg `0.0095` n `6`; index avg `-0.0003` n `27`; metal avg `-0.0259` n `21`; unknown avg `0.2227` n `1270`
- 1h: commodity avg `0.0681` n `13`; crypto_alt avg `-0.0773` n `240`; crypto_major avg `-0.2282` n `8`; equity avg `-0.4177` n `169`; fx avg `0.0204` n `6`; index avg `-0.0446` n `27`; metal avg `-0.0517` n `21`; unknown avg `0.6155` n `1260`
- 4h: commodity avg `0.3193` n `13`; crypto_alt avg `0.321` n `240`; crypto_major avg `-0.1278` n `8`; equity avg `-0.4227` n `169`; fx avg `-0.0067` n `6`; index avg `-0.0428` n `27`; metal avg `-0.1161` n `21`; unknown avg `85.0838` n `1204`
- 24h: commodity avg `-0.6064` n `13`; crypto_alt avg `0.7954` n `240`; crypto_major avg `-2.5884` n `8`; equity avg `2.6899` n `169`; fx avg `0.1163` n `6`; index avg `-0.0082` n `27`; metal avg `-0.2574` n `21`; unknown avg `11.0049` n `1136`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1226`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1159`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1058`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.105`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1028`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1012`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0999`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
