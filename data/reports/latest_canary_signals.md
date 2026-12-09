# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T00:37:27.668914+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.03` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0322` n `13`; crypto_alt avg `-0.0758` n `240`; crypto_major avg `-0.0846` n `8`; equity avg `-0.0211` n `169`; fx avg `0.0179` n `6`; index avg `-0.0137` n `27`; metal avg `0.023` n `21`; unknown avg `0.3735` n `1274`
- 1h: commodity avg `-0.0309` n `13`; crypto_alt avg `0.1125` n `240`; crypto_major avg `-0.1781` n `8`; equity avg `0.166` n `169`; fx avg `0.091` n `6`; index avg `0.0072` n `27`; metal avg `0.1019` n `21`; unknown avg `1.0346` n `1240`
- 4h: commodity avg `-0.0791` n `13`; crypto_alt avg `-0.1997` n `240`; crypto_major avg `-0.3459` n `8`; equity avg `-0.5154` n `169`; fx avg `0.0667` n `6`; index avg `-0.062` n `27`; metal avg `-0.0312` n `21`; unknown avg `43.4069` n `1145`
- 24h: commodity avg `0.242` n `13`; crypto_alt avg `0.8137` n `240`; crypto_major avg `0.5626` n `8`; equity avg `0.0443` n `169`; fx avg `0.2248` n `6`; index avg `0.0753` n `27`; metal avg `-0.186` n `21`; unknown avg `0.6461` n `1078`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1547`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1528`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1065`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
