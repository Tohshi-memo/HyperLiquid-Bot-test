# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T06:37:38.329148+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0038` n `13`; crypto_alt avg `-0.0326` n `240`; crypto_major avg `-0.0465` n `8`; equity avg `-0.0004` n `170`; fx avg `0.0` n `6`; index avg `-0.0012` n `27`; metal avg `-0.0104` n `21`; unknown avg `-0.1436` n `1288`
- 1h: commodity avg `-0.0072` n `13`; crypto_alt avg `0.5333` n `240`; crypto_major avg `0.596` n `8`; equity avg `0.1109` n `170`; fx avg `0.0003` n `6`; index avg `0.0034` n `27`; metal avg `0.0076` n `21`; unknown avg `0.5085` n `1242`
- 4h: commodity avg `-0.0106` n `13`; crypto_alt avg `0.3409` n `240`; crypto_major avg `0.0685` n `8`; equity avg `0.0335` n `170`; fx avg `-0.0309` n `6`; index avg `0.0027` n `27`; metal avg `-0.0134` n `21`; unknown avg `-0.0795` n `1230`
- 24h: commodity avg `0.0311` n `13`; crypto_alt avg `-0.5019` n `240`; crypto_major avg `-0.5456` n `8`; equity avg `-0.3225` n `170`; fx avg `-0.0308` n `6`; index avg `-0.0175` n `27`; metal avg `-0.0325` n `21`; unknown avg `5.0289` n `922`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1205`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0641`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0626`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0621`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
