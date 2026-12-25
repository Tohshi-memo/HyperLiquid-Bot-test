# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T17:37:29.755962+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0059` n `13`; crypto_alt avg `-0.1545` n `240`; crypto_major avg `-0.1933` n `8`; equity avg `-0.0091` n `198`; fx avg `-0.0045` n `6`; index avg `0.0011` n `27`; metal avg `-0.0047` n `21`; unknown avg `0.1023` n `1376`
- 1h: commodity avg `0.0123` n `13`; crypto_alt avg `-0.0968` n `240`; crypto_major avg `-0.2035` n `8`; equity avg `0.001` n `198`; fx avg `-0.0038` n `6`; index avg `0.0038` n `27`; metal avg `-0.0129` n `21`; unknown avg `0.1198` n `1356`
- 4h: commodity avg `0.0047` n `13`; crypto_alt avg `-0.7019` n `240`; crypto_major avg `-0.6376` n `8`; equity avg `-0.1263` n `198`; fx avg `0.0004` n `6`; index avg `-0.0192` n `27`; metal avg `0.0531` n `21`; unknown avg `2.632` n `1338`
- 24h: commodity avg `-0.0472` n `13`; crypto_alt avg `-1.0606` n `240`; crypto_major avg `-0.7895` n `8`; equity avg `-0.6811` n `198`; fx avg `-0.044` n `6`; index avg `-0.1027` n `27`; metal avg `0.1223` n `21`; unknown avg `5.1261` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1099`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0753`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
