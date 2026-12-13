# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T03:52:32.691273+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0124` n `13`; crypto_alt avg `-0.2067` n `240`; crypto_major avg `-0.1681` n `8`; equity avg `-0.0162` n `169`; fx avg `-0.0068` n `6`; index avg `0.0004` n `27`; metal avg `-0.001` n `21`; unknown avg `-0.052` n `1274`
- 1h: commodity avg `0.0143` n `13`; crypto_alt avg `-0.2951` n `240`; crypto_major avg `0.1463` n `8`; equity avg `0.0482` n `169`; fx avg `-0.0137` n `6`; index avg `-0.0019` n `27`; metal avg `0.0109` n `21`; unknown avg `-0.374` n `1262`
- 4h: commodity avg `0.0159` n `13`; crypto_alt avg `0.5467` n `240`; crypto_major avg `0.9058` n `8`; equity avg `0.2318` n `169`; fx avg `-0.0101` n `6`; index avg `0.0227` n `27`; metal avg `0.0183` n `21`; unknown avg `1.867` n `1244`
- 24h: commodity avg `0.0842` n `13`; crypto_alt avg `-0.1679` n `240`; crypto_major avg `0.8549` n `8`; equity avg `0.3155` n `169`; fx avg `0.0008` n `6`; index avg `0.004` n `27`; metal avg `0.017` n `21`; unknown avg `110.2161` n `1097`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1562`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1314`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1147`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1013`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1013`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
