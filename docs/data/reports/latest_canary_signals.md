# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T10:07:28.657451+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0322` n `13`; crypto_alt avg `-0.0766` n `240`; crypto_major avg `0.0194` n `8`; equity avg `0.0656` n `209`; fx avg `-0.0055` n `6`; index avg `0.0069` n `27`; metal avg `-0.0301` n `21`; unknown avg `3.382` n `1483`
- 1h: commodity avg `0.0303` n `13`; crypto_alt avg `-0.1404` n `240`; crypto_major avg `-0.1522` n `8`; equity avg `0.1854` n `209`; fx avg `0.047` n `6`; index avg `0.0252` n `27`; metal avg `-0.063` n `21`; unknown avg `1.0821` n `1483`
- 4h: commodity avg `0.2857` n `13`; crypto_alt avg `-0.4051` n `240`; crypto_major avg `-0.7811` n `8`; equity avg `-0.4094` n `209`; fx avg `0.1155` n `6`; index avg `-0.0283` n `27`; metal avg `-0.0573` n `21`; unknown avg `1.9604` n `1416`
- 24h: commodity avg `0.8664` n `13`; crypto_alt avg `1.8813` n `240`; crypto_major avg `2.8565` n `8`; equity avg `-0.9086` n `209`; fx avg `-0.0055` n `6`; index avg `-0.1622` n `27`; metal avg `1.0002` n `21`; unknown avg `16.3757` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1646`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1632`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1387`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1362`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1162`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.107`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1012`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0984`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
