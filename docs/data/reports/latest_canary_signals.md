# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T23:22:32.511952+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0561` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0288` n `13`; crypto_alt avg `0.0339` n `240`; crypto_major avg `0.1008` n `8`; equity avg `-0.1373` n `169`; fx avg `-0.0003` n `6`; index avg `-0.0196` n `27`; metal avg `-0.0757` n `21`; unknown avg `0.0242` n `1262`
- 1h: commodity avg `-0.0142` n `13`; crypto_alt avg `-0.6088` n `240`; crypto_major avg `-0.7171` n `8`; equity avg `-0.3354` n `169`; fx avg `-0.0059` n `6`; index avg `-0.0269` n `27`; metal avg `-0.0425` n `21`; unknown avg `1.7609` n `1218`
- 4h: commodity avg `-0.1936` n `13`; crypto_alt avg `-1.2004` n `240`; crypto_major avg `-1.1332` n `8`; equity avg `-0.9461` n `169`; fx avg `-0.0494` n `6`; index avg `-0.0771` n `27`; metal avg `-0.2427` n `21`; unknown avg `254.0019` n `1134`
- 24h: commodity avg `-0.008` n `13`; crypto_alt avg `-2.1683` n `240`; crypto_major avg `-4.3407` n `8`; equity avg `-5.2986` n `169`; fx avg `-0.1923` n `6`; index avg `-0.5663` n `27`; metal avg `-1.3894` n `21`; unknown avg `582.488` n `1010`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1757`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1495`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1359`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1046`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0934`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0847`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
