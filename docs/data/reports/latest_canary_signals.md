# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T21:07:41.955596+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0363` n `13`; crypto_alt avg `-0.1272` n `240`; crypto_major avg `-0.1071` n `8`; equity avg `-0.0323` n `206`; fx avg `0.0026` n `6`; index avg `-0.0066` n `27`; metal avg `-0.0057` n `21`; unknown avg `0.7278` n `1283`
- 1h: commodity avg `0.2301` n `13`; crypto_alt avg `-0.1251` n `240`; crypto_major avg `-0.2723` n `8`; equity avg `0.4145` n `206`; fx avg `-0.0083` n `6`; index avg `0.0472` n `27`; metal avg `0.0478` n `21`; unknown avg `3.8565` n `1251`
- 4h: commodity avg `0.1525` n `13`; crypto_alt avg `-1.0191` n `240`; crypto_major avg `-0.8216` n `8`; equity avg `-0.1224` n `206`; fx avg `-0.0162` n `6`; index avg `-0.0105` n `27`; metal avg `0.0401` n `21`; unknown avg `0.9723` n `1233`
- 24h: commodity avg `-0.5589` n `13`; crypto_alt avg `0.7807` n `240`; crypto_major avg `-0.3203` n `8`; equity avg `-0.8862` n `206`; fx avg `-0.0853` n `6`; index avg `-0.101` n `27`; metal avg `-0.2262` n `21`; unknown avg `1.3016` n `1152`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1959`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1813`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1375`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1364`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1307`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1188`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1007`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
