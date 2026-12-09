# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T21:07:38.041365+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0565` n `13`; crypto_alt avg `0.2319` n `240`; crypto_major avg `0.353` n `8`; equity avg `0.6624` n `169`; fx avg `-0.0033` n `6`; index avg `0.0464` n `27`; metal avg `0.0293` n `21`; unknown avg `0.6788` n `1214`
- 1h: commodity avg `-0.0112` n `13`; crypto_alt avg `-0.0463` n `240`; crypto_major avg `0.0135` n `8`; equity avg `0.4211` n `169`; fx avg `0.0243` n `6`; index avg `0.0541` n `27`; metal avg `0.348` n `21`; unknown avg `2.4533` n `1198`
- 4h: commodity avg `0.0384` n `13`; crypto_alt avg `-0.6035` n `240`; crypto_major avg `-0.6475` n `8`; equity avg `0.7661` n `169`; fx avg `0.0228` n `6`; index avg `0.0785` n `27`; metal avg `0.4343` n `21`; unknown avg `4.842` n `1186`
- 24h: commodity avg `-0.2495` n `13`; crypto_alt avg `-0.0826` n `240`; crypto_major avg `3.1154` n `8`; equity avg `2.2181` n `169`; fx avg `0.1156` n `6`; index avg `0.1565` n `27`; metal avg `0.7236` n `21`; unknown avg `195.1939` n `1056`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1352`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1171`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1002`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.071`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0686`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0509`, n `668`, weak_sample_signal
