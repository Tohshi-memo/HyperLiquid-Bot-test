# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T12:22:35.116141+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0495` n `13`; crypto_alt avg `-0.0717` n `240`; crypto_major avg `0.0148` n `8`; equity avg `-0.0809` n `188`; fx avg `0.0052` n `6`; index avg `-0.0103` n `27`; metal avg `-0.0034` n `21`; unknown avg `0.1997` n `1362`
- 1h: commodity avg `0.1254` n `13`; crypto_alt avg `-0.4544` n `240`; crypto_major avg `-0.4162` n `8`; equity avg `-0.0722` n `188`; fx avg `0.0229` n `6`; index avg `-0.0136` n `27`; metal avg `0.0124` n `21`; unknown avg `0.8136` n `1288`
- 4h: commodity avg `0.2705` n `13`; crypto_alt avg `0.2518` n `240`; crypto_major avg `0.9607` n `8`; equity avg `-0.1739` n `188`; fx avg `0.008` n `6`; index avg `-0.0594` n `27`; metal avg `-0.0459` n `21`; unknown avg `-0.0598` n `1222`
- 24h: commodity avg `0.8691` n `13`; crypto_alt avg `-1.2682` n `240`; crypto_major avg `-0.4587` n `8`; equity avg `-2.6276` n `187`; fx avg `0.0837` n `6`; index avg `-0.3139` n `27`; metal avg `-0.4701` n `21`; unknown avg `-0.2361` n `996`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1208`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1112`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0791`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0718`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0631`, n `668`, weak_sample_signal
