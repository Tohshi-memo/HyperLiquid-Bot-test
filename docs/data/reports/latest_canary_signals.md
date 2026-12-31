# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T05:37:26.762802+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0042` n `13`; crypto_alt avg `-0.106` n `240`; crypto_major avg `0.1341` n `8`; equity avg `0.0632` n `206`; fx avg `-0.0137` n `6`; index avg `0.0035` n `27`; metal avg `-0.0832` n `21`; unknown avg `0.271` n `1509`
- 1h: commodity avg `0.0038` n `13`; crypto_alt avg `-0.0923` n `240`; crypto_major avg `0.3165` n `8`; equity avg `-0.0367` n `206`; fx avg `-0.0246` n `6`; index avg `-0.0117` n `27`; metal avg `-0.231` n `21`; unknown avg `0.5926` n `1477`
- 4h: commodity avg `0.0646` n `13`; crypto_alt avg `0.2163` n `240`; crypto_major avg `0.7744` n `8`; equity avg `0.128` n `206`; fx avg `-0.0776` n `6`; index avg `0.0265` n `27`; metal avg `1.2019` n `21`; unknown avg `0.9544` n `1459`
- 24h: commodity avg `0.1626` n `13`; crypto_alt avg `2.9417` n `240`; crypto_major avg `3.5634` n `8`; equity avg `-0.7891` n `206`; fx avg `-0.179` n `6`; index avg `-0.1678` n `27`; metal avg `0.8581` n `21`; unknown avg `160.6635` n `1098`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1745`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1674`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1386`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1327`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1161`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1084`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1057`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1036`, n `668`, weak_sample_signal
