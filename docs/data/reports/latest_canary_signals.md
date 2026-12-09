# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T12:37:24.854693+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.1` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0233` n `13`; crypto_alt avg `0.4493` n `240`; crypto_major avg `0.6837` n `8`; equity avg `0.5919` n `169`; fx avg `0.0103` n `6`; index avg `0.0512` n `27`; metal avg `0.043` n `21`; unknown avg `0.2309` n `1274`
- 1h: commodity avg `0.0596` n `13`; crypto_alt avg `0.306` n `240`; crypto_major avg `0.8355` n `8`; equity avg `0.3762` n `169`; fx avg `0.0337` n `6`; index avg `0.0383` n `27`; metal avg `0.0016` n `21`; unknown avg `0.4592` n `1248`
- 4h: commodity avg `-0.2341` n `13`; crypto_alt avg `-0.0923` n `240`; crypto_major avg `1.1901` n `8`; equity avg `0.5153` n `169`; fx avg `0.0437` n `6`; index avg `0.0638` n `27`; metal avg `0.0017` n `21`; unknown avg `64.0949` n `1208`
- 24h: commodity avg `-0.3067` n `13`; crypto_alt avg `-1.576` n `240`; crypto_major avg `1.2798` n `8`; equity avg `-1.2759` n `169`; fx avg `0.2105` n `6`; index avg `-0.0921` n `27`; metal avg `0.0957` n `21`; unknown avg `2.6759` n `1082`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1834`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0976`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
