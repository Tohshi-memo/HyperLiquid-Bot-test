# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T14:07:28.455576+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0245` n `13`; crypto_alt avg `0.0328` n `240`; crypto_major avg `0.0429` n `8`; equity avg `-0.0127` n `209`; fx avg `0.0223` n `6`; index avg `0.0034` n `27`; metal avg `0.0934` n `21`; unknown avg `0.2017` n `1483`
- 1h: commodity avg `-0.256` n `13`; crypto_alt avg `-0.2482` n `240`; crypto_major avg `-0.0628` n `8`; equity avg `0.1876` n `209`; fx avg `-0.0017` n `6`; index avg `0.037` n `27`; metal avg `0.3805` n `21`; unknown avg `0.4578` n `1481`
- 4h: commodity avg `-0.2814` n `13`; crypto_alt avg `0.1158` n `240`; crypto_major avg `0.6928` n `8`; equity avg `-0.2222` n `209`; fx avg `-0.0667` n `6`; index avg `-0.0041` n `27`; metal avg `0.2345` n `21`; unknown avg `2.6581` n `1465`
- 24h: commodity avg `0.4591` n `13`; crypto_alt avg `1.5647` n `240`; crypto_major avg `3.2234` n `8`; equity avg `-1.6979` n `209`; fx avg `-0.0981` n `6`; index avg `-0.2028` n `27`; metal avg `1.16` n `21`; unknown avg `18.0453` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1633`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.162`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1382`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1343`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1169`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1049`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1027`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
