# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T15:37:37.055476+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0987` n `13`; crypto_alt avg `0.4543` n `240`; crypto_major avg `0.4621` n `8`; equity avg `-0.4036` n `188`; fx avg `0.0039` n `6`; index avg `-0.0234` n `27`; metal avg `0.0335` n `21`; unknown avg `1.2148` n `1362`
- 1h: commodity avg `0.1625` n `13`; crypto_alt avg `0.064` n `240`; crypto_major avg `0.0066` n `8`; equity avg `-0.2856` n `188`; fx avg `-0.0162` n `6`; index avg `-0.006` n `27`; metal avg `0.2103` n `21`; unknown avg `0.0098` n `1342`
- 4h: commodity avg `0.3364` n `13`; crypto_alt avg `-0.4799` n `240`; crypto_major avg `-0.3261` n `8`; equity avg `-0.2737` n `188`; fx avg `0.012` n `6`; index avg `0.0162` n `27`; metal avg `0.2722` n `21`; unknown avg `-0.107` n `1326`
- 24h: commodity avg `0.9371` n `13`; crypto_alt avg `-0.5725` n `240`; crypto_major avg `0.0001` n `8`; equity avg `-2.0909` n `188`; fx avg `0.0548` n `6`; index avg `-0.193` n `27`; metal avg `-0.0265` n `21`; unknown avg `0.3581` n `992`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1285`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1232`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1182`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.072`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0716`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0707`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0669`, n `668`, weak_sample_signal
