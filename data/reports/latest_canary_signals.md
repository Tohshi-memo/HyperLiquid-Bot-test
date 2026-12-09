# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T05:37:31.810873+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.13` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0004` n `13`; crypto_alt avg `0.2368` n `240`; crypto_major avg `0.2614` n `8`; equity avg `0.1588` n `169`; fx avg `0.0153` n `6`; index avg `0.0126` n `27`; metal avg `0.0788` n `21`; unknown avg `0.2306` n `1274`
- 1h: commodity avg `0.0514` n `13`; crypto_alt avg `-0.0495` n `240`; crypto_major avg `0.1634` n `8`; equity avg `0.0389` n `169`; fx avg `-0.0017` n `6`; index avg `-0.0081` n `27`; metal avg `-0.0776` n `21`; unknown avg `1.2394` n `1260`
- 4h: commodity avg `-0.0855` n `13`; crypto_alt avg `-0.3874` n `240`; crypto_major avg `0.0527` n `8`; equity avg `-0.4845` n `169`; fx avg `0.0204` n `6`; index avg `-0.0462` n `27`; metal avg `0.241` n `21`; unknown avg `3.9616` n `1248`
- 24h: commodity avg `0.1492` n `13`; crypto_alt avg `-1.0828` n `240`; crypto_major avg `-0.272` n `8`; equity avg `-1.9549` n `169`; fx avg `0.0829` n `6`; index avg `-0.135` n `27`; metal avg `-0.2165` n `21`; unknown avg `1.3397` n `1082`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1178`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1142`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1135`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1033`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1022`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0872`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
