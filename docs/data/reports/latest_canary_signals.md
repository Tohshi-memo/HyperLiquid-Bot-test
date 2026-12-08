# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T23:22:30.090093+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.67` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.021` n `13`; crypto_alt avg `0.0382` n `240`; crypto_major avg `0.2129` n `8`; equity avg `-0.0835` n `169`; fx avg `0.0106` n `6`; index avg `-0.0054` n `27`; metal avg `0.0121` n `21`; unknown avg `0.0051` n `1274`
- 1h: commodity avg `-0.0363` n `13`; crypto_alt avg `0.2192` n `240`; crypto_major avg `0.3029` n `8`; equity avg `-0.2137` n `169`; fx avg `-0.0018` n `6`; index avg `-0.0199` n `27`; metal avg `-0.0454` n `21`; unknown avg `-0.154` n `1208`
- 4h: commodity avg `-0.08` n `13`; crypto_alt avg `-0.3989` n `240`; crypto_major avg `-0.2352` n `8`; equity avg `-0.4996` n `169`; fx avg `0.0071` n `6`; index avg `-0.0529` n `27`; metal avg `-0.1053` n `21`; unknown avg `-0.0931` n `1141`
- 24h: commodity avg `0.2779` n `13`; crypto_alt avg `0.5757` n `240`; crypto_major avg `-0.1951` n `8`; equity avg `0.2782` n `169`; fx avg `0.1372` n `6`; index avg `0.1169` n `27`; metal avg `-0.3694` n `21`; unknown avg `0.5572` n `1078`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1446`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1238`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1033`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0894`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.089`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
