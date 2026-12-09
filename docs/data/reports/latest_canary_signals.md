# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T12:07:33.280104+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.11` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0088` n `13`; crypto_alt avg `-0.2888` n `240`; crypto_major avg `-0.1543` n `8`; equity avg `-0.1661` n `169`; fx avg `0.0112` n `6`; index avg `-0.0127` n `27`; metal avg `-0.0352` n `21`; unknown avg `0.5441` n `1248`
- 1h: commodity avg `0.0605` n `13`; crypto_alt avg `-0.5614` n `240`; crypto_major avg `-0.3344` n `8`; equity avg `-0.4014` n `169`; fx avg `0.0175` n `6`; index avg `-0.023` n `27`; metal avg `-0.047` n `21`; unknown avg `0.76` n `1248`
- 4h: commodity avg `-0.213` n `13`; crypto_alt avg `-0.5089` n `240`; crypto_major avg `0.3504` n `8`; equity avg `-0.1914` n `169`; fx avg `0.0451` n `6`; index avg `-0.0054` n `27`; metal avg `0.0129` n `21`; unknown avg `447.1991` n `1158`
- 24h: commodity avg `-0.2539` n `13`; crypto_alt avg `-2.1494` n `240`; crypto_major avg `0.2643` n `8`; equity avg `-1.921` n `169`; fx avg `0.1816` n `6`; index avg `-0.1378` n `27`; metal avg `-0.0284` n `21`; unknown avg `0.5865` n `1072`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1734`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1097`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0657`, n `668`, weak_sample_signal
