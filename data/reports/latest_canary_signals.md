# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T22:07:27.830227+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0556` n `13`; crypto_alt avg `0.0971` n `240`; crypto_major avg `0.0833` n `8`; equity avg `-0.0244` n `170`; fx avg `-0.0039` n `6`; index avg `-0.0001` n `27`; metal avg `-0.0024` n `21`; unknown avg `0.4806` n `1258`
- 1h: commodity avg `0.0569` n `13`; crypto_alt avg `0.044` n `240`; crypto_major avg `0.2412` n `8`; equity avg `0.2236` n `170`; fx avg `-0.0042` n `6`; index avg `0.0261` n `27`; metal avg `0.0468` n `21`; unknown avg `6.1618` n `1248`
- 4h: commodity avg `0.1829` n `13`; crypto_alt avg `1.1771` n `240`; crypto_major avg `1.8419` n `8`; equity avg `2.0233` n `170`; fx avg `0.0069` n `6`; index avg `0.1969` n `27`; metal avg `0.4068` n `21`; unknown avg `3.5975` n `1204`
- 24h: commodity avg `0.8968` n `13`; crypto_alt avg `-0.7161` n `240`; crypto_major avg `-2.0892` n `8`; equity avg `3.5404` n `170`; fx avg `-0.0166` n `6`; index avg `0.3763` n `27`; metal avg `-0.2755` n `21`; unknown avg `2.6192` n `1131`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1568`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0679`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0605`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0553`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0545`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.048`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0458`, n `668`, weak_sample_signal
