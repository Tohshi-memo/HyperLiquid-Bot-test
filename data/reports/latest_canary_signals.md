# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T21:22:35.231762+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0644` n `13`; crypto_alt avg `0.1383` n `240`; crypto_major avg `0.2766` n `8`; equity avg `-0.0063` n `206`; fx avg `-0.0067` n `6`; index avg `-0.0056` n `27`; metal avg `-0.0101` n `21`; unknown avg `3.6997` n `1509`
- 1h: commodity avg `0.2066` n `13`; crypto_alt avg `-0.1335` n `240`; crypto_major avg `-0.1252` n `8`; equity avg `0.1075` n `206`; fx avg `-0.011` n `6`; index avg `0.0109` n `27`; metal avg `-0.041` n `21`; unknown avg `5.263` n `1251`
- 4h: commodity avg `0.1672` n `13`; crypto_alt avg `-0.8831` n `240`; crypto_major avg `-0.527` n `8`; equity avg `-0.2914` n `206`; fx avg `-0.0227` n `6`; index avg `-0.0441` n `27`; metal avg `0.0213` n `21`; unknown avg `1.4568` n `1233`
- 24h: commodity avg `-0.4926` n `13`; crypto_alt avg `0.9583` n `240`; crypto_major avg `0.0662` n `8`; equity avg `-0.8682` n `206`; fx avg `-0.0824` n `6`; index avg `-0.1067` n `27`; metal avg `-0.2215` n `21`; unknown avg `1.9434` n `1154`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.196`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1813`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1404`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1362`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1333`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1214`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.113`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1066`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1033`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
