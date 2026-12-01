# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T20:52:34.891981+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.005` n `13`; crypto_alt avg `-0.0214` n `240`; crypto_major avg `0.1589` n `8`; equity avg `-0.1298` n `168`; fx avg `0.0029` n `6`; index avg `-0.0025` n `27`; metal avg `-0.0235` n `21`; unknown avg `0.0762` n `1266`
- 1h: commodity avg `0.0238` n `13`; crypto_alt avg `0.0153` n `240`; crypto_major avg `0.1529` n `8`; equity avg `-0.0812` n `168`; fx avg `0.0002` n `6`; index avg `0.0185` n `27`; metal avg `-0.0306` n `21`; unknown avg `4.9396` n `1252`
- 4h: commodity avg `-0.1657` n `13`; crypto_alt avg `0.0587` n `240`; crypto_major avg `0.3821` n `8`; equity avg `0.1209` n `168`; fx avg `0.0422` n `6`; index avg `0.0334` n `27`; metal avg `0.065` n `21`; unknown avg `8.3135` n `1236`
- 24h: commodity avg `1.2421` n `13`; crypto_alt avg `3.0514` n `240`; crypto_major avg `3.3929` n `8`; equity avg `2.8215` n `168`; fx avg `0.111` n `6`; index avg `0.2268` n `27`; metal avg `0.0408` n `21`; unknown avg `193.6791` n `1086`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0725`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0661`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.055`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0546`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0495`, n `668`, weak_sample_signal
