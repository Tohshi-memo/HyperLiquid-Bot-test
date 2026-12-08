# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T05:52:26.106538+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0103` n `13`; crypto_alt avg `0.4288` n `240`; crypto_major avg `0.6244` n `8`; equity avg `0.1924` n `169`; fx avg `0.0029` n `6`; index avg `0.0139` n `27`; metal avg `0.0745` n `21`; unknown avg `131.6844` n `1272`
- 1h: commodity avg `0.0906` n `13`; crypto_alt avg `0.7089` n `240`; crypto_major avg `0.7686` n `8`; equity avg `0.2185` n `169`; fx avg `0.0205` n `6`; index avg `0.0445` n `27`; metal avg `0.1114` n `21`; unknown avg `143.2761` n `1254`
- 4h: commodity avg `0.0789` n `13`; crypto_alt avg `1.4191` n `240`; crypto_major avg `1.5533` n `8`; equity avg `1.4333` n `169`; fx avg `0.0733` n `6`; index avg `0.1695` n `27`; metal avg `0.0619` n `21`; unknown avg `16.1734` n `1238`
- 24h: commodity avg `-1.0758` n `13`; crypto_alt avg `1.0284` n `240`; crypto_major avg `-1.0329` n `8`; equity avg `3.3392` n `169`; fx avg `0.1167` n `6`; index avg `0.0841` n `27`; metal avg `0.0425` n `21`; unknown avg `177.334` n `1002`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1357`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1266`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1214`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1081`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1072`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.089`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0866`, n `668`, weak_sample_signal
