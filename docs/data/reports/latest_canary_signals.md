# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T11:52:27.650170+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1106` n `13`; crypto_alt avg `-0.1246` n `240`; crypto_major avg `-0.1016` n `8`; equity avg `0.3053` n `169`; fx avg `0.0021` n `6`; index avg `0.038` n `27`; metal avg `0.0922` n `21`; unknown avg `0.2724` n `1273`
- 1h: commodity avg `0.0485` n `13`; crypto_alt avg `-0.1864` n `240`; crypto_major avg `-0.3315` n `8`; equity avg `0.4538` n `169`; fx avg `-0.0018` n `6`; index avg `0.0589` n `27`; metal avg `0.1457` n `21`; unknown avg `0.1779` n `1261`
- 4h: commodity avg `-0.1993` n `13`; crypto_alt avg `1.5038` n `240`; crypto_major avg `1.0376` n `8`; equity avg `2.383` n `169`; fx avg `0.0178` n `6`; index avg `0.2734` n `27`; metal avg `0.5101` n `21`; unknown avg `3.1848` n `1166`
- 24h: commodity avg `-0.6937` n `13`; crypto_alt avg `-1.5556` n `240`; crypto_major avg `-2.6303` n `8`; equity avg `-2.1606` n `169`; fx avg `-0.1052` n `6`; index avg `-0.3597` n `27`; metal avg `-0.4225` n `21`; unknown avg `-0.288` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1491`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.138`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1187`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1109`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0992`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
