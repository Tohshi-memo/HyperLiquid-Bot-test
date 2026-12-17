# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T00:22:28.314861+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0125` n `13`; crypto_alt avg `-0.1792` n `240`; crypto_major avg `-0.0995` n `8`; equity avg `-0.0635` n `170`; fx avg `0.0183` n `6`; index avg `-0.0015` n `27`; metal avg `0.0124` n `21`; unknown avg `-0.132` n `1280`
- 1h: commodity avg `0.0061` n `13`; crypto_alt avg `0.0933` n `240`; crypto_major avg `0.0059` n `8`; equity avg `-0.3984` n `170`; fx avg `-0.0348` n `6`; index avg `-0.0652` n `27`; metal avg `-0.0754` n `21`; unknown avg `0.1145` n `1252`
- 4h: commodity avg `0.0399` n `13`; crypto_alt avg `0.6702` n `240`; crypto_major avg `0.4239` n `8`; equity avg `-0.0064` n `170`; fx avg `-0.0262` n `6`; index avg `-0.0401` n `27`; metal avg `0.1397` n `21`; unknown avg `0.2341` n `1172`
- 24h: commodity avg `0.8663` n `13`; crypto_alt avg `0.5043` n `240`; crypto_major avg `-0.5297` n `8`; equity avg `4.1577` n `170`; fx avg `-0.1577` n `6`; index avg `0.4607` n `27`; metal avg `-0.0759` n `21`; unknown avg `2.3098` n `1105`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1588`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0755`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0682`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0614`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0555`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0539`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0495`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0454`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0413`, n `668`, weak_sample_signal
