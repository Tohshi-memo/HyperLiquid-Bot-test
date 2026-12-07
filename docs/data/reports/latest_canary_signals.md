# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T08:52:41.633401+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0304` n `13`; crypto_alt avg `0.0272` n `240`; crypto_major avg `0.0196` n `8`; equity avg `-0.0605` n `169`; fx avg `0.0059` n `6`; index avg `-0.0131` n `27`; metal avg `0.0198` n `21`; unknown avg `0.0339` n `1268`
- 1h: commodity avg `0.0764` n `13`; crypto_alt avg `0.5847` n `240`; crypto_major avg `0.9894` n `8`; equity avg `0.1225` n `169`; fx avg `0.0196` n `6`; index avg `-0.0094` n `27`; metal avg `0.0933` n `21`; unknown avg `0.1995` n `1078`
- 4h: commodity avg `-0.0313` n `13`; crypto_alt avg `1.0438` n `240`; crypto_major avg `1.3844` n `8`; equity avg `0.1475` n `169`; fx avg `-0.0005` n `6`; index avg `0.0014` n `27`; metal avg `0.1375` n `21`; unknown avg `0.2198` n `1054`
- 24h: commodity avg `0.2077` n `13`; crypto_alt avg `5.1181` n `240`; crypto_major avg `6.4486` n `8`; equity avg `0.1124` n `169`; fx avg `-0.0874` n `6`; index avg `0.0585` n `27`; metal avg `0.1452` n `21`; unknown avg `1.0546` n `965`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1698`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1348`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1279`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1087`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1086`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
