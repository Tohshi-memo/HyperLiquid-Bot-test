# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T17:37:26.131574+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0182` n `13`; crypto_alt avg `0.416` n `240`; crypto_major avg `0.584` n `8`; equity avg `0.3769` n `169`; fx avg `-0.0007` n `6`; index avg `0.0188` n `27`; metal avg `-0.0172` n `21`; unknown avg `0.2778` n `1268`
- 1h: commodity avg `0.0189` n `13`; crypto_alt avg `0.2947` n `240`; crypto_major avg `0.7346` n `8`; equity avg `0.829` n `169`; fx avg `-0.0014` n `6`; index avg `0.0479` n `27`; metal avg `0.0063` n `21`; unknown avg `52.1169` n `1258`
- 4h: commodity avg `-0.2271` n `13`; crypto_alt avg `-0.774` n `240`; crypto_major avg `-0.7418` n `8`; equity avg `-0.6911` n `169`; fx avg `0.0725` n `6`; index avg `-0.0642` n `27`; metal avg `-0.079` n `21`; unknown avg `59.7489` n `1240`
- 24h: commodity avg `-0.081` n `13`; crypto_alt avg `1.5709` n `240`; crypto_major avg `-0.4028` n `8`; equity avg `4.5577` n `169`; fx avg `0.1341` n `6`; index avg `0.133` n `27`; metal avg `0.0398` n `21`; unknown avg `12.461` n `1134`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1404`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.127`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1021`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0839`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
