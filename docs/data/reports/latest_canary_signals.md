# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T21:37:28.875879+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0324` n `13`; crypto_alt avg `0.1081` n `240`; crypto_major avg `0.2123` n `8`; equity avg `0.0724` n `169`; fx avg `0.0274` n `6`; index avg `0.0095` n `27`; metal avg `-0.0437` n `21`; unknown avg `2.1199` n `1266`
- 1h: commodity avg `-0.0778` n `13`; crypto_alt avg `-0.313` n `240`; crypto_major avg `-0.336` n `8`; equity avg `-0.9181` n `169`; fx avg `0.034` n `6`; index avg `-0.076` n `27`; metal avg `-0.1359` n `21`; unknown avg `0.6268` n `1204`
- 4h: commodity avg `-0.0759` n `13`; crypto_alt avg `-0.6442` n `240`; crypto_major avg `-0.5862` n `8`; equity avg `-1.677` n `169`; fx avg `-0.0783` n `6`; index avg `-0.18` n `27`; metal avg `-0.4101` n `21`; unknown avg `3.0469` n `1182`
- 24h: commodity avg `0.0033` n `13`; crypto_alt avg `-1.2375` n `240`; crypto_major avg `-3.3516` n `8`; equity avg `-4.3543` n `169`; fx avg `-0.1673` n `6`; index avg `-0.5315` n `27`; metal avg `-1.4036` n `21`; unknown avg `556.668` n `1050`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1741`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1491`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.133`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1051`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0708`, n `668`, weak_sample_signal
