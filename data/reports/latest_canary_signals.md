# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T00:52:32.319404+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.099` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0235` n `13`; crypto_alt avg `-0.2793` n `240`; crypto_major avg `-0.3794` n `8`; equity avg `-0.3397` n `169`; fx avg `-0.0128` n `6`; index avg `-0.0531` n `27`; metal avg `-0.1052` n `21`; unknown avg `0.355` n `1274`
- 1h: commodity avg `-0.047` n `13`; crypto_alt avg `-0.8231` n `240`; crypto_major avg `-1.1791` n `8`; equity avg `-0.6359` n `169`; fx avg `-0.0596` n `6`; index avg `-0.0801` n `27`; metal avg `-0.133` n `21`; unknown avg `1.0715` n `1236`
- 4h: commodity avg `-0.0774` n `13`; crypto_alt avg `0.4788` n `240`; crypto_major avg `-0.0909` n `8`; equity avg `1.0689` n `169`; fx avg `-0.0665` n `6`; index avg `0.0139` n `27`; metal avg `-0.1807` n `21`; unknown avg `91.8838` n `1144`
- 24h: commodity avg `-0.1985` n `13`; crypto_alt avg `0.3657` n `240`; crypto_major avg `2.7296` n `8`; equity avg `3.0013` n `169`; fx avg `-0.0086` n `6`; index avg `0.155` n `27`; metal avg `0.4263` n `21`; unknown avg `152.6923` n `1006`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1175`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1023`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
