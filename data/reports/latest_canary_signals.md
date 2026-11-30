# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T20:37:36.832195+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0127` n `13`; crypto_alt avg `0.3242` n `239`; crypto_major avg `0.3481` n `8`; equity avg `0.0595` n `168`; fx avg `-0.0269` n `6`; index avg `0.0088` n `27`; metal avg `-0.0047` n `21`; unknown avg `1.8027` n `1265`
- 1h: commodity avg `0.0838` n `13`; crypto_alt avg `0.2819` n `239`; crypto_major avg `0.2775` n `8`; equity avg `0.0094` n `168`; fx avg `-0.0232` n `6`; index avg `0.0113` n `27`; metal avg `-0.0011` n `21`; unknown avg `7.4769` n `1253`
- 4h: commodity avg `-0.2274` n `13`; crypto_alt avg `-0.2455` n `239`; crypto_major avg `-0.4482` n `8`; equity avg `0.3783` n `168`; fx avg `-0.0002` n `6`; index avg `0.0741` n `27`; metal avg `0.0117` n `21`; unknown avg `5.0547` n `1253`
- 24h: commodity avg `-0.415` n `13`; crypto_alt avg `-0.8471` n `239`; crypto_major avg `-1.457` n `8`; equity avg `1.7344` n `168`; fx avg `-0.2763` n `6`; index avg `0.2555` n `27`; metal avg `-0.4591` n `21`; unknown avg `14.0176` n `1025`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1068`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0626`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0485`, n `668`, weak_sample_signal
