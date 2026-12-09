# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T09:07:37.851527+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.56` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0939` n `13`; crypto_alt avg `-0.115` n `240`; crypto_major avg `-0.0957` n `8`; equity avg `0.0178` n `169`; fx avg `0.0` n `6`; index avg `0.0084` n `27`; metal avg `-0.0115` n `21`; unknown avg `-0.2684` n `1240`
- 1h: commodity avg `-0.1868` n `13`; crypto_alt avg `0.0665` n `240`; crypto_major avg `0.229` n `8`; equity avg `0.1827` n `169`; fx avg `0.0071` n `6`; index avg `0.0219` n `27`; metal avg `0.0396` n `21`; unknown avg `0.2951` n `1154`
- 4h: commodity avg `-0.1721` n `13`; crypto_alt avg `0.4498` n `240`; crypto_major avg `1.3653` n `8`; equity avg `0.2301` n `169`; fx avg `0.0615` n `6`; index avg `0.0146` n `27`; metal avg `0.0232` n `21`; unknown avg `1.2044` n `1134`
- 24h: commodity avg `-0.2269` n `13`; crypto_alt avg `-1.4772` n `240`; crypto_major avg `0.5426` n `8`; equity avg `-2.0733` n `169`; fx avg `0.1404` n `6`; index avg `-0.1551` n `27`; metal avg `-0.1517` n `21`; unknown avg `0.5329` n `1078`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1726`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.112`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1043`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0962`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.09`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
