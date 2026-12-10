# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T20:22:31.883247+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.046` n `13`; crypto_alt avg `-0.2224` n `240`; crypto_major avg `-0.2014` n `8`; equity avg `-0.103` n `169`; fx avg `0.0323` n `6`; index avg `-0.0108` n `27`; metal avg `-0.002` n `21`; unknown avg `0.0319` n `1262`
- 1h: commodity avg `-0.018` n `13`; crypto_alt avg `-0.0918` n `240`; crypto_major avg `0.096` n `8`; equity avg `0.1158` n `169`; fx avg `-0.0253` n `6`; index avg `-0.0063` n `27`; metal avg `-0.0458` n `21`; unknown avg `130.9352` n `1248`
- 4h: commodity avg `0.07` n `13`; crypto_alt avg `-0.5195` n `240`; crypto_major avg `-0.4438` n `8`; equity avg `-1.2904` n `169`; fx avg `-0.0791` n `6`; index avg `-0.1676` n `27`; metal avg `-0.3273` n `21`; unknown avg `3.7087` n `1246`
- 24h: commodity avg `0.3249` n `13`; crypto_alt avg `0.5236` n `240`; crypto_major avg `-1.4391` n `8`; equity avg `-1.6462` n `169`; fx avg `-0.1471` n `6`; index avg `-0.2516` n `27`; metal avg `-0.633` n `21`; unknown avg `225.374` n `1072`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1716`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1422`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1268`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0937`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0682`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0592`, n `668`, weak_sample_signal
