# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T20:22:35.412840+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0877` n `13`; crypto_alt avg `0.1473` n `240`; crypto_major avg `0.1288` n `8`; equity avg `0.3002` n `206`; fx avg `-0.004` n `6`; index avg `0.0306` n `27`; metal avg `0.0788` n `21`; unknown avg `0.6062` n `1509`
- 1h: commodity avg `0.183` n `13`; crypto_alt avg `0.2381` n `240`; crypto_major avg `0.3357` n `8`; equity avg `0.208` n `206`; fx avg `-0.0138` n `6`; index avg `0.0219` n `27`; metal avg `-0.0228` n `21`; unknown avg `0.1272` n `1463`
- 4h: commodity avg `-0.0531` n `13`; crypto_alt avg `-0.9992` n `240`; crypto_major avg `-0.5778` n `8`; equity avg `-0.3349` n `206`; fx avg `-0.0274` n `6`; index avg `-0.0474` n `27`; metal avg `-0.0149` n `21`; unknown avg `1.2242` n `1447`
- 24h: commodity avg `-0.6853` n `13`; crypto_alt avg `1.1738` n `240`; crypto_major avg `0.2047` n `8`; equity avg `-1.0055` n `206`; fx avg `-0.0805` n `6`; index avg `-0.1252` n `27`; metal avg `-0.1816` n `21`; unknown avg `1.7197` n `1164`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1947`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1801`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.135`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1327`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1258`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1183`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1127`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.0978`, n `668`, weak_sample_signal
