# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T12:07:29.276458+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1091` n `13`; crypto_alt avg `-0.0325` n `240`; crypto_major avg `-0.0646` n `8`; equity avg `0.0539` n `206`; fx avg `0.0074` n `6`; index avg `0.0198` n `27`; metal avg `-0.0041` n `21`; unknown avg `0.1702` n `1466`
- 1h: commodity avg `0.0505` n `13`; crypto_alt avg `0.1666` n `240`; crypto_major avg `0.1644` n `8`; equity avg `0.1692` n `206`; fx avg `-0.0027` n `6`; index avg `0.0323` n `27`; metal avg `-0.0558` n `21`; unknown avg `-0.0627` n `1468`
- 4h: commodity avg `-0.1762` n `13`; crypto_alt avg `0.6495` n `240`; crypto_major avg `0.3231` n `8`; equity avg `0.3547` n `206`; fx avg `-0.0419` n `6`; index avg `0.049` n `27`; metal avg `-0.3566` n `21`; unknown avg `1.2637` n `1468`
- 24h: commodity avg `-0.8293` n `13`; crypto_alt avg `2.0573` n `240`; crypto_major avg `0.4728` n `8`; equity avg `-0.4642` n `206`; fx avg `-0.2182` n `6`; index avg `-0.003` n `27`; metal avg `-0.7942` n `21`; unknown avg `1.4637` n `1072`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1688`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1582`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1264`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1195`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1178`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0878`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
