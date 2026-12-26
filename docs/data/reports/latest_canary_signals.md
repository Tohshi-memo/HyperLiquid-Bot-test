# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T02:37:31.376695+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0004` n `13`; crypto_alt avg `-0.0321` n `240`; crypto_major avg `0.0013` n `8`; equity avg `-0.0278` n `198`; fx avg `0.0062` n `6`; index avg `0.0001` n `27`; metal avg `-0.0005` n `21`; unknown avg `-0.168` n `1374`
- 1h: commodity avg `-0.0224` n `13`; crypto_alt avg `-0.2046` n `240`; crypto_major avg `-0.2397` n `8`; equity avg `-0.0326` n `198`; fx avg `0.0101` n `6`; index avg `0.0032` n `27`; metal avg `0.0178` n `21`; unknown avg `1.1435` n `1354`
- 4h: commodity avg `-0.1095` n `13`; crypto_alt avg `0.5915` n `240`; crypto_major avg `-0.172` n `8`; equity avg `-0.0197` n `198`; fx avg `0.034` n `6`; index avg `0.0026` n `27`; metal avg `-0.0234` n `21`; unknown avg `132.6219` n `1286`
- 24h: commodity avg `0.076` n `13`; crypto_alt avg `0.3705` n `240`; crypto_major avg `0.1398` n `8`; equity avg `-0.3311` n `198`; fx avg `0.0252` n `6`; index avg `-0.0426` n `27`; metal avg `0.0647` n `21`; unknown avg `161.6585` n `1072`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1134`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0864`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0701`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0688`, n `668`, weak_sample_signal
