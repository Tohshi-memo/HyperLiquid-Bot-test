# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T06:37:26.675407+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0309` n `13`; crypto_alt avg `-0.0723` n `240`; crypto_major avg `-0.288` n `8`; equity avg `-0.1837` n `169`; fx avg `0.0039` n `6`; index avg `-0.0157` n `27`; metal avg `-0.0308` n `21`; unknown avg `1.1255` n `1274`
- 1h: commodity avg `-0.0227` n `13`; crypto_alt avg `0.0399` n `240`; crypto_major avg `0.0083` n `8`; equity avg `-0.1492` n `169`; fx avg `-0.0032` n `6`; index avg `-0.0015` n `27`; metal avg `-0.1187` n `21`; unknown avg `2.173` n `1234`
- 4h: commodity avg `-0.0325` n `13`; crypto_alt avg `0.9326` n `240`; crypto_major avg `-0.0484` n `8`; equity avg `-0.0941` n `169`; fx avg `0.0238` n `6`; index avg `0.014` n `27`; metal avg `0.0702` n `21`; unknown avg `1.0646` n `1222`
- 24h: commodity avg `-0.32` n `13`; crypto_alt avg `2.1977` n `240`; crypto_major avg `2.5576` n `8`; equity avg `2.2706` n `169`; fx avg `0.0618` n `6`; index avg `0.1407` n `27`; metal avg `0.1264` n `21`; unknown avg `399.5342` n `1010`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1421`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1212`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1085`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0589`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0566`, n `668`, weak_sample_signal
