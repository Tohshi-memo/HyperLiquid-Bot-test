# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T09:22:33.633517+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.52` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0146` n `13`; crypto_alt avg `-0.1755` n `240`; crypto_major avg `-0.1089` n `8`; equity avg `-0.1864` n `169`; fx avg `0.0045` n `6`; index avg `-0.0082` n `27`; metal avg `-0.0102` n `21`; unknown avg `3.5308` n `1276`
- 1h: commodity avg `-0.1748` n `13`; crypto_alt avg `-0.0851` n `240`; crypto_major avg `0.302` n `8`; equity avg `0.0427` n `169`; fx avg `0.0052` n `6`; index avg `0.0306` n `27`; metal avg `0.0177` n `21`; unknown avg `6.2886` n `1198`
- 4h: commodity avg `-0.1459` n `13`; crypto_alt avg `0.5795` n `240`; crypto_major avg `1.3669` n `8`; equity avg `0.2795` n `169`; fx avg `0.0671` n `6`; index avg `0.0396` n `27`; metal avg `0.1054` n `21`; unknown avg `7.5165` n `1134`
- 24h: commodity avg `-0.2055` n `13`; crypto_alt avg `-1.7749` n `240`; crypto_major avg `0.2444` n `8`; equity avg `-2.1579` n `169`; fx avg `0.1388` n `6`; index avg `-0.1486` n `27`; metal avg `-0.1696` n `21`; unknown avg `0.4445` n `1080`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1743`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1053`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0984`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.09`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
