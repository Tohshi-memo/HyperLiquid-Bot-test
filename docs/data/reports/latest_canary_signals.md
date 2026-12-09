# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T05:52:28.249806+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.1` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0051` n `13`; crypto_alt avg `-0.2131` n `240`; crypto_major avg `-0.2538` n `8`; equity avg `-0.102` n `169`; fx avg `0.002` n `6`; index avg `-0.0144` n `27`; metal avg `-0.0995` n `21`; unknown avg `0.3019` n `1272`
- 1h: commodity avg `0.0303` n `13`; crypto_alt avg `-0.3897` n `240`; crypto_major avg `-0.2122` n `8`; equity avg `-0.1791` n `169`; fx avg `0.0062` n `6`; index avg `-0.0333` n `27`; metal avg `-0.164` n `21`; unknown avg `0.9729` n `1258`
- 4h: commodity avg `0.0058` n `13`; crypto_alt avg `-0.9412` n `240`; crypto_major avg `-0.7236` n `8`; equity avg `-0.9089` n `169`; fx avg `0.0252` n `6`; index avg `-0.0909` n `27`; metal avg `0.1463` n `21`; unknown avg `3.6325` n `1250`
- 24h: commodity avg `0.1341` n `13`; crypto_alt avg `-1.7162` n `240`; crypto_major avg `-1.1415` n `8`; equity avg `-2.2398` n `169`; fx avg `0.0821` n `6`; index avg `-0.1631` n `27`; metal avg `-0.3884` n `21`; unknown avg `0.6652` n `1082`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1202`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1038`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1006`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0933`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
