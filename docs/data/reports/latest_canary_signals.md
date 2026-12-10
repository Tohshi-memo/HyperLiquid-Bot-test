# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T16:22:33.382262+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0777` n `13`; crypto_alt avg `0.2456` n `240`; crypto_major avg `0.3545` n `8`; equity avg `0.0631` n `169`; fx avg `0.0212` n `6`; index avg `0.0013` n `27`; metal avg `-0.0687` n `21`; unknown avg `-0.139` n `1264`
- 1h: commodity avg `-0.1122` n `13`; crypto_alt avg `0.0411` n `240`; crypto_major avg `-0.0055` n `8`; equity avg `-0.8926` n `169`; fx avg `0.0175` n `6`; index avg `-0.1139` n `27`; metal avg `-0.1484` n `21`; unknown avg `1.3615` n `1246`
- 4h: commodity avg `0.1236` n `13`; crypto_alt avg `-0.5842` n `240`; crypto_major avg `-0.6644` n `8`; equity avg `-1.2933` n `169`; fx avg `-0.0695` n `6`; index avg `-0.1905` n `27`; metal avg `-0.4477` n `21`; unknown avg `0.4584` n `1246`
- 24h: commodity avg `0.1377` n `13`; crypto_alt avg `-1.1271` n `240`; crypto_major avg `-3.3643` n `8`; equity avg `-1.986` n `169`; fx avg `-0.0854` n `6`; index avg `-0.2663` n `27`; metal avg `-0.5757` n `21`; unknown avg `76.7201` n `1072`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1605`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1321`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1205`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0977`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0748`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0738`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0696`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0673`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0544`, n `668`, weak_sample_signal
