# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T07:07:32.563962+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0839` n `13`; crypto_alt avg `-0.1546` n `240`; crypto_major avg `-0.1795` n `8`; equity avg `-0.0255` n `206`; fx avg `0.0183` n `6`; index avg `-0.0125` n `27`; metal avg `-0.0097` n `21`; unknown avg `0.7324` n `1479`
- 1h: commodity avg `0.0454` n `13`; crypto_alt avg `-0.3848` n `240`; crypto_major avg `-0.5384` n `8`; equity avg `-0.3917` n `206`; fx avg `0.0168` n `6`; index avg `-0.0303` n `27`; metal avg `0.0178` n `21`; unknown avg `1.2241` n `1475`
- 4h: commodity avg `0.1774` n `13`; crypto_alt avg `-0.0736` n `240`; crypto_major avg `0.1636` n `8`; equity avg `-0.5211` n `206`; fx avg `-0.0371` n `6`; index avg `-0.0612` n `27`; metal avg `0.13` n `21`; unknown avg `3.4221` n `1433`
- 24h: commodity avg `0.4728` n `13`; crypto_alt avg `2.8611` n `240`; crypto_major avg `3.2568` n `8`; equity avg `-1.0171` n `206`; fx avg `-0.1386` n `6`; index avg `-0.1763` n `27`; metal avg `0.8884` n `21`; unknown avg `13.4724` n `1088`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1714`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1656`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1322`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1314`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1138`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1065`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1055`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1037`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1021`, n `668`, weak_sample_signal
