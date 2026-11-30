# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T11:22:28.323904+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0917` n `13`; crypto_alt avg `0.0507` n `239`; crypto_major avg `0.0196` n `8`; equity avg `0.0315` n `168`; fx avg `0.0001` n `6`; index avg `-0.0031` n `27`; metal avg `-0.0241` n `21`; unknown avg `14.3263` n `1267`
- 1h: commodity avg `-0.1188` n `13`; crypto_alt avg `0.0786` n `239`; crypto_major avg `0.0188` n `8`; equity avg `0.3099` n `168`; fx avg `-0.0051` n `6`; index avg `0.0127` n `27`; metal avg `-0.0012` n `21`; unknown avg `133.9058` n `1213`
- 4h: commodity avg `-0.1126` n `13`; crypto_alt avg `0.0832` n `239`; crypto_major avg `-0.3401` n `8`; equity avg `-0.0812` n `168`; fx avg `-0.0595` n `6`; index avg `-0.0206` n `27`; metal avg `-0.1581` n `21`; unknown avg `138.8677` n `1167`
- 24h: commodity avg `0.0362` n `13`; crypto_alt avg `2.7033` n `239`; crypto_major avg `2.7981` n `8`; equity avg `2.7768` n `168`; fx avg `-0.1371` n `6`; index avg `0.3671` n `27`; metal avg `0.0249` n `20`; unknown avg `259.9012` n `1020`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1452`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.135`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1147`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0692`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0645`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.06`, n `668`, weak_sample_signal
