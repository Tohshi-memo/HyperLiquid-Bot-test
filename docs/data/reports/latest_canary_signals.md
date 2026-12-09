# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T05:07:27.240985+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.2` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0462` n `13`; crypto_alt avg `-0.1304` n `240`; crypto_major avg `-0.1087` n `8`; equity avg `-0.0004` n `169`; fx avg `-0.0099` n `6`; index avg `0.0017` n `27`; metal avg `-0.0512` n `21`; unknown avg `-0.1063` n `1258`
- 1h: commodity avg `0.0661` n `13`; crypto_alt avg `-0.0412` n `240`; crypto_major avg `-0.0091` n `8`; equity avg `0.0091` n `169`; fx avg `-0.0015` n `6`; index avg `-0.0133` n `27`; metal avg `-0.0417` n `21`; unknown avg `0.7829` n `1252`
- 4h: commodity avg `0.0147` n `13`; crypto_alt avg `-0.6266` n `240`; crypto_major avg `-0.2316` n `8`; equity avg `-0.525` n `169`; fx avg `-0.0031` n `6`; index avg `-0.0336` n `27`; metal avg `0.3378` n `21`; unknown avg `3.8422` n `1246`
- 24h: commodity avg `0.2317` n `13`; crypto_alt avg `-0.9013` n `240`; crypto_major avg `-0.3972` n `8`; equity avg `-1.9359` n `169`; fx avg `0.0799` n `6`; index avg `-0.1042` n `27`; metal avg `-0.2032` n `21`; unknown avg `1.5903` n `1084`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1218`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.116`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1047`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1039`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1036`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1006`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0962`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
