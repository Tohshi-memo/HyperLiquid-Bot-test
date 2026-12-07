# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T10:30:05.753845+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0029` n `13`; crypto_alt avg `-0.293` n `240`; crypto_major avg `-0.3026` n `8`; equity avg `-0.1151` n `169`; fx avg `0.0046` n `6`; index avg `-0.0121` n `27`; metal avg `-0.0518` n `21`; unknown avg `-0.0127` n `1270`
- 1h: commodity avg `0.0209` n `13`; crypto_alt avg `-0.4223` n `240`; crypto_major avg `-0.5767` n `8`; equity avg `-0.5667` n `169`; fx avg `-0.0065` n `6`; index avg `-0.0469` n `27`; metal avg `-0.1321` n `21`; unknown avg `0.096` n `1258`
- 4h: commodity avg `-0.161` n `13`; crypto_alt avg `0.003` n `240`; crypto_major avg `0.1183` n `8`; equity avg `0.1066` n `169`; fx avg `0.0103` n `6`; index avg `0.0428` n `27`; metal avg `-0.0162` n `21`; unknown avg `345.8977` n `1080`
- 24h: commodity avg `0.0106` n `13`; crypto_alt avg `3.6106` n `240`; crypto_major avg `4.5902` n `8`; equity avg `-0.3928` n `169`; fx avg `-0.0717` n `6`; index avg `0.055` n `27`; metal avg `0.0226` n `21`; unknown avg `159.2263` n `1023`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1576`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1238`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1207`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1103`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1032`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0841`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
