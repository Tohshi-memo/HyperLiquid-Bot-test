# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T04:52:47.241075+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0038` n `13`; crypto_alt avg `0.215` n `240`; crypto_major avg `0.3639` n `8`; equity avg `0.0525` n `206`; fx avg `-0.0041` n `6`; index avg `0.0067` n `27`; metal avg `0.0071` n `21`; unknown avg `0.7833` n `1505`
- 1h: commodity avg `-0.0031` n `13`; crypto_alt avg `0.3384` n `240`; crypto_major avg `0.2905` n `8`; equity avg `0.0545` n `206`; fx avg `0.0083` n `6`; index avg `0.0053` n `27`; metal avg `0.2471` n `21`; unknown avg `2.2701` n `1463`
- 4h: commodity avg `0.4385` n `13`; crypto_alt avg `1.1183` n `240`; crypto_major avg `1.3867` n `8`; equity avg `0.3161` n `206`; fx avg `-0.0663` n `6`; index avg `0.0544` n `27`; metal avg `1.5143` n `21`; unknown avg `1.9352` n `1459`
- 24h: commodity avg `0.1763` n `13`; crypto_alt avg `4.3823` n `240`; crypto_major avg `4.8226` n `8`; equity avg `-0.2451` n `206`; fx avg `-0.1545` n `6`; index avg `-0.116` n `27`; metal avg `1.2976` n `21`; unknown avg `160.167` n `1102`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1748`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1677`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1384`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1331`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1222`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1159`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1088`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1087`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0997`, n `668`, weak_sample_signal
