# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T06:52:29.429551+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0027` n `13`; crypto_alt avg `0.1997` n `239`; crypto_major avg `0.0917` n `8`; equity avg `0.1867` n `168`; fx avg `0.0271` n `6`; index avg `0.0164` n `27`; metal avg `0.0347` n `21`; unknown avg `-0.0874` n `1263`
- 1h: commodity avg `0.0342` n `13`; crypto_alt avg `0.1778` n `239`; crypto_major avg `0.0853` n `8`; equity avg `0.4518` n `168`; fx avg `0.0273` n `6`; index avg `0.052` n `27`; metal avg `0.0402` n `21`; unknown avg `0.3123` n `1241`
- 4h: commodity avg `0.2068` n `13`; crypto_alt avg `0.0183` n `239`; crypto_major avg `0.0694` n `8`; equity avg `1.4032` n `168`; fx avg `-0.0507` n `6`; index avg `0.1791` n `27`; metal avg `0.0141` n `21`; unknown avg `4.9221` n `1229`
- 24h: commodity avg `0.2172` n `13`; crypto_alt avg `1.3192` n `239`; crypto_major avg `1.9138` n `8`; equity avg `2.3074` n `168`; fx avg `-0.0843` n `6`; index avg `0.3206` n `27`; metal avg `0.0653` n `20`; unknown avg `185.9522` n `964`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1453`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1343`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1192`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1157`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.077`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0637`, n `668`, weak_sample_signal
