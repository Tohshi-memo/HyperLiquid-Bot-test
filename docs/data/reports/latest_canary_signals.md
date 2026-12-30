# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T21:37:53.730494+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0227` n `13`; crypto_alt avg `0.5733` n `240`; crypto_major avg `0.8166` n `8`; equity avg `0.0584` n `206`; fx avg `0.0039` n `6`; index avg `0.0031` n `27`; metal avg `0.0297` n `21`; unknown avg `1.717` n `1499`
- 1h: commodity avg `0.2154` n `13`; crypto_alt avg `0.4047` n `240`; crypto_major avg `0.823` n `8`; equity avg `0.0008` n `206`; fx avg `-0.0031` n `6`; index avg `-0.0051` n `27`; metal avg `-0.01` n `21`; unknown avg `4.8396` n `1249`
- 4h: commodity avg `0.1818` n `13`; crypto_alt avg `-0.4404` n `240`; crypto_major avg `0.1988` n `8`; equity avg `-0.1944` n `206`; fx avg `-0.0201` n `6`; index avg `-0.0368` n `27`; metal avg `0.0614` n `21`; unknown avg `2.3538` n `1231`
- 24h: commodity avg `-0.4643` n `13`; crypto_alt avg `1.4992` n `240`; crypto_major avg `0.9608` n `8`; equity avg `-0.8025` n `206`; fx avg `-0.0817` n `6`; index avg `-0.1029` n `27`; metal avg `-0.2264` n `21`; unknown avg `1.8289` n `1156`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1946`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1803`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1416`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1358`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1344`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1239`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1104`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1056`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
