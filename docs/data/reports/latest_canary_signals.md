# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T06:37:31.763640+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.22` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0058` n `13`; crypto_alt avg `-0.192` n `240`; crypto_major avg `-0.2189` n `8`; equity avg `-0.1245` n `169`; fx avg `0.003` n `6`; index avg `-0.0118` n `27`; metal avg `-0.0544` n `21`; unknown avg `1.6591` n `1274`
- 1h: commodity avg `-0.0317` n `13`; crypto_alt avg `-0.1628` n `240`; crypto_major avg `-0.2433` n `8`; equity avg `-0.144` n `169`; fx avg `0.0124` n `6`; index avg `-0.0084` n `27`; metal avg `-0.1355` n `21`; unknown avg `-0.2132` n `1226`
- 4h: commodity avg `-0.0707` n `13`; crypto_alt avg `-0.1052` n `240`; crypto_major avg `0.3303` n `8`; equity avg `-0.4105` n `169`; fx avg `0.0182` n `6`; index avg `-0.0474` n `27`; metal avg `0.1085` n `21`; unknown avg `0.0494` n `1218`
- 24h: commodity avg `0.1174` n `13`; crypto_alt avg `-1.9094` n `240`; crypto_major avg `-1.0615` n `8`; equity avg `-2.5389` n `169`; fx avg `0.0739` n `6`; index avg `-0.1685` n `27`; metal avg `-0.4165` n `21`; unknown avg `1.0403` n `1084`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.131`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.128`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1093`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1038`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
