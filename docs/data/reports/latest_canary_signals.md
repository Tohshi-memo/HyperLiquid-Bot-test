# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T09:52:29.672127+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.67` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0025` n `13`; crypto_alt avg `-0.1019` n `240`; crypto_major avg `-0.1185` n `8`; equity avg `-0.0699` n `169`; fx avg `0.0095` n `6`; index avg `-0.0088` n `27`; metal avg `0.0028` n `21`; unknown avg `0.3075` n `1274`
- 1h: commodity avg `-0.173` n `13`; crypto_alt avg `-0.5458` n `240`; crypto_major avg `-0.5384` n `8`; equity avg `-0.3569` n `169`; fx avg `0.0089` n `6`; index avg `-0.0175` n `27`; metal avg `-0.0136` n `21`; unknown avg `-0.072` n `1240`
- 4h: commodity avg `-0.2347` n `13`; crypto_alt avg `0.2837` n `240`; crypto_major avg `1.0203` n `8`; equity avg `0.0332` n `169`; fx avg `0.0542` n `6`; index avg `0.0236` n `27`; metal avg `0.1347` n `21`; unknown avg `44.9067` n `1134`
- 24h: commodity avg `-0.3268` n `13`; crypto_alt avg `-2.0847` n `240`; crypto_major avg `0.0127` n `8`; equity avg `-2.092` n `169`; fx avg `0.1392` n `6`; index avg `-0.1467` n `27`; metal avg `-0.154` n `21`; unknown avg `46.5448` n `1082`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1736`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1056`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1054`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1007`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0909`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0896`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
