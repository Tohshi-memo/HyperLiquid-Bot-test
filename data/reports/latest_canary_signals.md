# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T09:37:33.380296+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0756` n `13`; crypto_alt avg `-0.0633` n `240`; crypto_major avg `-0.2589` n `8`; equity avg `-0.2397` n `168`; fx avg `-0.0015` n `6`; index avg `-0.0288` n `27`; metal avg `-0.0427` n `21`; unknown avg `0.1627` n `1265`
- 1h: commodity avg `0.0379` n `13`; crypto_alt avg `-0.4208` n `240`; crypto_major avg `-0.8058` n `8`; equity avg `-0.22` n `168`; fx avg `0.0292` n `6`; index avg `-0.0278` n `27`; metal avg `-0.0441` n `21`; unknown avg `166.004` n `1261`
- 4h: commodity avg `0.139` n `13`; crypto_alt avg `0.0208` n `240`; crypto_major avg `-0.3901` n `8`; equity avg `-0.4445` n `168`; fx avg `0.0919` n `6`; index avg `-0.0551` n `27`; metal avg `0.0908` n `21`; unknown avg `8.491` n `1212`
- 24h: commodity avg `1.2319` n `13`; crypto_alt avg `-1.1337` n `240`; crypto_major avg `-1.6419` n `8`; equity avg `-0.1` n `168`; fx avg `0.0202` n `6`; index avg `0.0058` n `27`; metal avg `-0.1524` n `21`; unknown avg `3.3004` n `1102`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0967`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.072`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0644`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0626`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.058`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0542`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0523`, n `668`, weak_sample_signal
