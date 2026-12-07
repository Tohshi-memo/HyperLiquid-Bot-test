# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T17:22:27.454418+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.045` n `13`; crypto_alt avg `-0.0205` n `240`; crypto_major avg `-0.0791` n `8`; equity avg `-0.1455` n `169`; fx avg `-0.0036` n `6`; index avg `-0.0154` n `27`; metal avg `-0.0386` n `21`; unknown avg `0.3311` n `1270`
- 1h: commodity avg `-0.1299` n `13`; crypto_alt avg `-0.8568` n `240`; crypto_major avg `-0.7473` n `8`; equity avg `-0.0388` n `169`; fx avg `0.0023` n `6`; index avg `0.0142` n `27`; metal avg `-0.0239` n `21`; unknown avg `32.4821` n `1256`
- 4h: commodity avg `-0.275` n `13`; crypto_alt avg `-0.0553` n `240`; crypto_major avg `-0.1909` n `8`; equity avg `-0.8047` n `169`; fx avg `0.0112` n `6`; index avg `-0.0578` n `27`; metal avg `-0.1541` n `21`; unknown avg `383.3222` n `1246`
- 24h: commodity avg `-0.5927` n `13`; crypto_alt avg `-0.0771` n `240`; crypto_major avg `-0.8011` n `8`; equity avg `-3.6354` n `169`; fx avg `-0.0589` n `6`; index avg `-0.2924` n `27`; metal avg `-0.4735` n `21`; unknown avg `157.0122` n `1029`

## Correlations

- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1299`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1201`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1174`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1174`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1065`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1012`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0806`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
