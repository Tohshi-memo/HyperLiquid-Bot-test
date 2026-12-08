# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T06:07:28.501363+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0218` n `13`; crypto_alt avg `0.1586` n `240`; crypto_major avg `-0.1919` n `8`; equity avg `0.1067` n `169`; fx avg `0.0092` n `6`; index avg `0.0124` n `27`; metal avg `-0.0269` n `21`; unknown avg `0.358` n `1236`
- 1h: commodity avg `0.0595` n `13`; crypto_alt avg `0.7359` n `240`; crypto_major avg `0.456` n `8`; equity avg `0.2451` n `169`; fx avg `0.0232` n `6`; index avg `0.0368` n `27`; metal avg `0.0473` n `21`; unknown avg `1.7341` n `1236`
- 4h: commodity avg `0.0484` n `13`; crypto_alt avg `1.4849` n `240`; crypto_major avg `1.2336` n `8`; equity avg `1.0993` n `169`; fx avg `0.0907` n `6`; index avg `0.1398` n `27`; metal avg `-0.0683` n `21`; unknown avg `0.3331` n `1212`
- 24h: commodity avg `-1.0881` n `13`; crypto_alt avg `1.0976` n `240`; crypto_major avg `-1.5635` n `8`; equity avg `3.4687` n `169`; fx avg `0.1178` n `6`; index avg `0.0988` n `27`; metal avg `-0.0841` n `21`; unknown avg `174.5473` n `998`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1347`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1255`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.12`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1086`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1067`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
