# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T02:22:30.749730+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2259` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0388` n `13`; crypto_alt avg `0.2321` n `240`; crypto_major avg `0.0264` n `8`; equity avg `-0.002` n `169`; fx avg `-0.0217` n `6`; index avg `0.0211` n `27`; metal avg `0.0088` n `21`; unknown avg `-0.0415` n `1272`
- 1h: commodity avg `0.0062` n `13`; crypto_alt avg `-0.1906` n `240`; crypto_major avg `-0.6621` n `8`; equity avg `-0.9582` n `169`; fx avg `0.0047` n `6`; index avg `-0.0543` n `27`; metal avg `-0.1599` n `21`; unknown avg `2.9987` n `1258`
- 4h: commodity avg `-0.1624` n `13`; crypto_alt avg `-0.5854` n `240`; crypto_major avg `-1.4251` n `8`; equity avg `-2.0327` n `169`; fx avg `-0.015` n `6`; index avg `-0.1992` n `27`; metal avg `-0.7627` n `21`; unknown avg `3.9571` n `1194`
- 24h: commodity avg `-0.3797` n `13`; crypto_alt avg `0.4617` n `240`; crypto_major avg `2.2572` n `8`; equity avg `1.2676` n `169`; fx avg `0.0608` n `6`; index avg `0.0338` n `27`; metal avg `-0.0416` n `21`; unknown avg `152.9671` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1495`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.127`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1049`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0909`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.076`, n `668`, weak_sample_signal
