# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T10:07:27.798256+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.016` n `13`; crypto_alt avg `0.2053` n `240`; crypto_major avg `0.5386` n `8`; equity avg `0.0196` n `169`; fx avg `-0.0026` n `6`; index avg `-0.0061` n `27`; metal avg `0.0038` n `21`; unknown avg `0.4652` n `1251`
- 1h: commodity avg `0.0093` n `13`; crypto_alt avg `-0.1887` n `240`; crypto_major avg `-0.1085` n `8`; equity avg `-0.1745` n `169`; fx avg `-0.0135` n `6`; index avg `-0.0225` n `27`; metal avg `0.0072` n `21`; unknown avg `1.3203` n `1253`
- 4h: commodity avg `0.0471` n `13`; crypto_alt avg `-0.1264` n `240`; crypto_major avg `0.1733` n `8`; equity avg `-0.0592` n `169`; fx avg `-0.0261` n `6`; index avg `-0.0094` n `27`; metal avg `-0.0004` n `21`; unknown avg `3.5999` n `1211`
- 24h: commodity avg `-0.3778` n `13`; crypto_alt avg `-9.9892` n `240`; crypto_major avg `-9.2435` n `8`; equity avg `-1.2755` n `169`; fx avg `0.0122` n `6`; index avg `-0.1251` n `27`; metal avg `1.088` n `21`; unknown avg `2.392` n `1063`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1095`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1058`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0883`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
