# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T21:52:55.407421+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0023` n `13`; crypto_alt avg `-0.0712` n `240`; crypto_major avg `-0.0749` n `8`; equity avg `-0.0511` n `206`; fx avg `0.0094` n `6`; index avg `-0.0104` n `27`; metal avg `0.0227` n `21`; unknown avg `1.5315` n `1509`
- 1h: commodity avg `0.1259` n `13`; crypto_alt avg `0.5136` n `240`; crypto_major avg `0.9116` n `8`; equity avg `-0.0315` n `206`; fx avg `0.0093` n `6`; index avg `-0.0195` n `27`; metal avg `0.0366` n `21`; unknown avg `4.8009` n `1279`
- 4h: commodity avg `0.1519` n `13`; crypto_alt avg `-0.2774` n `240`; crypto_major avg `0.6206` n `8`; equity avg `0.0876` n `206`; fx avg `-0.0177` n `6`; index avg `-0.0102` n `27`; metal avg `0.1141` n `21`; unknown avg `2.9795` n `1229`
- 24h: commodity avg `-0.4829` n `13`; crypto_alt avg `1.3399` n `240`; crypto_major avg `0.7432` n `8`; equity avg `-0.8253` n `206`; fx avg `-0.073` n `6`; index avg `-0.1147` n `27`; metal avg `-0.2097` n `21`; unknown avg `2.2536` n `1152`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1931`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1793`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1419`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1352`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1348`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1266`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
