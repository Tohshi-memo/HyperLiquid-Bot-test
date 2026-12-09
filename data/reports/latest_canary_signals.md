# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T11:37:27.712409+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.17` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0504` n `13`; crypto_alt avg `-0.0176` n `240`; crypto_major avg `0.1651` n `8`; equity avg `-0.0178` n `169`; fx avg `0.0082` n `6`; index avg `-0.0017` n `27`; metal avg `-0.0127` n `21`; unknown avg `0.0493` n `1274`
- 1h: commodity avg `-0.1072` n `13`; crypto_alt avg `-0.128` n `240`; crypto_major avg `-0.0156` n `8`; equity avg `0.2936` n `169`; fx avg `-0.0053` n `6`; index avg `0.0305` n `27`; metal avg `0.0259` n `21`; unknown avg `255.3199` n `1258`
- 4h: commodity avg `-0.3414` n `13`; crypto_alt avg `-0.2771` n `240`; crypto_major avg `0.443` n `8`; equity avg `-0.0454` n `169`; fx avg `0.0389` n `6`; index avg `-0.0067` n `27`; metal avg `-0.0247` n `21`; unknown avg `109.204` n `1152`
- 24h: commodity avg `-0.4687` n `13`; crypto_alt avg `-1.9425` n `240`; crypto_major avg `0.2751` n `8`; equity avg `-1.8332` n `169`; fx avg `0.1352` n `6`; index avg `-0.1306` n `27`; metal avg `-0.0505` n `21`; unknown avg `0.5971` n `1080`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1748`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.113`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1028`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0894`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0701`, n `668`, weak_sample_signal
