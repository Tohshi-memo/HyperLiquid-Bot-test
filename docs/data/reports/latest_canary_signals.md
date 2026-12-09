# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T05:22:24.589079+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.18` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0114` n `13`; crypto_alt avg `-0.2821` n `240`; crypto_major avg `-0.1104` n `8`; equity avg `-0.2353` n `169`; fx avg `-0.0011` n `6`; index avg `-0.0332` n `27`; metal avg `-0.0921` n `21`; unknown avg `-0.0343` n `1272`
- 1h: commodity avg `0.0522` n `13`; crypto_alt avg `-0.3751` n `240`; crypto_major avg `-0.0449` n `8`; equity avg `-0.0635` n `169`; fx avg `-0.0199` n `6`; index avg `-0.0216` n `27`; metal avg `-0.1412` n `21`; unknown avg `2.0519` n `1262`
- 4h: commodity avg `-0.0128` n `13`; crypto_alt avg `-0.7623` n `240`; crypto_major avg `-0.3342` n `8`; equity avg `-0.6311` n `169`; fx avg `0.0097` n `6`; index avg `-0.0501` n `27`; metal avg `0.1209` n `21`; unknown avg `3.8081` n `1248`
- 24h: commodity avg `0.2118` n `13`; crypto_alt avg `-1.3923` n `240`; crypto_major avg `-0.6831` n `8`; equity avg `-2.1789` n `169`; fx avg `0.0894` n `6`; index avg `-0.1438` n `27`; metal avg `-0.2499` n `21`; unknown avg `1.4164` n `1084`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1179`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1098`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1074`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1041`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1029`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
