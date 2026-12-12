# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T00:37:30.782273+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.003` n `13`; crypto_alt avg `-0.1089` n `240`; crypto_major avg `-0.1216` n `8`; equity avg `0.0327` n `169`; fx avg `0.0` n `6`; index avg `0.0028` n `27`; metal avg `0.0029` n `21`; unknown avg `0.0575` n `1277`
- 1h: commodity avg `-0.0011` n `13`; crypto_alt avg `-0.0212` n `240`; crypto_major avg `0.3778` n `8`; equity avg `-0.0739` n `169`; fx avg `0.0269` n `6`; index avg `-0.0128` n `27`; metal avg `0.0123` n `21`; unknown avg `0.1571` n `1249`
- 4h: commodity avg `-0.0783` n `13`; crypto_alt avg `0.521` n `240`; crypto_major avg `1.0708` n `8`; equity avg `0.2172` n `169`; fx avg `-0.031` n `6`; index avg `0.0018` n `27`; metal avg `0.0811` n `21`; unknown avg `0.5465` n `1167`
- 24h: commodity avg `-1.2032` n `13`; crypto_alt avg `0.9892` n `240`; crypto_major avg `0.1808` n `8`; equity avg `1.9207` n `169`; fx avg `-0.0997` n `6`; index avg `0.1907` n `27`; metal avg `0.5433` n `21`; unknown avg `6.4516` n `954`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1749`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1173`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1142`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1113`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1008`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
