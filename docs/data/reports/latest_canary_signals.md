# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T05:52:33.143613+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0139` n `13`; crypto_alt avg `-0.1521` n `240`; crypto_major avg `0.0529` n `8`; equity avg `-0.0327` n `206`; fx avg `-0.0023` n `6`; index avg `-0.0052` n `27`; metal avg `0.0165` n `21`; unknown avg `3.5744` n `1508`
- 1h: commodity avg `0.007` n `13`; crypto_alt avg `0.8912` n `240`; crypto_major avg `1.2203` n `8`; equity avg `0.4315` n `206`; fx avg `0.0018` n `6`; index avg `0.0287` n `27`; metal avg `0.1943` n `21`; unknown avg `13.1786` n `1478`
- 4h: commodity avg `-0.1166` n `13`; crypto_alt avg `1.3117` n `240`; crypto_major avg `0.8807` n `8`; equity avg `0.1426` n `206`; fx avg `-0.063` n `6`; index avg `0.0208` n `27`; metal avg `0.1307` n `21`; unknown avg `174.1128` n `1450`
- 24h: commodity avg `-0.6829` n `13`; crypto_alt avg `0.475` n `240`; crypto_major avg `-1.3372` n `8`; equity avg `-1.173` n `206`; fx avg `-0.1091` n `6`; index avg `-0.0598` n `27`; metal avg `-0.387` n `21`; unknown avg `1.3737` n `1082`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1631`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1508`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1379`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1289`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0925`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0839`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
