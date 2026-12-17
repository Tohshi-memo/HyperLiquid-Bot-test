# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T05:52:27.357368+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0243` n `13`; crypto_alt avg `-0.0322` n `240`; crypto_major avg `0.017` n `8`; equity avg `0.0121` n `170`; fx avg `0.0012` n `6`; index avg `-0.0017` n `27`; metal avg `0.0262` n `21`; unknown avg `0.3967` n `1280`
- 1h: commodity avg `-0.0183` n `13`; crypto_alt avg `0.288` n `240`; crypto_major avg `0.0287` n `8`; equity avg `0.0865` n `170`; fx avg `-0.0114` n `6`; index avg `0.0133` n `27`; metal avg `0.0398` n `21`; unknown avg `7.003` n `1260`
- 4h: commodity avg `0.1988` n `13`; crypto_alt avg `1.483` n `240`; crypto_major avg `0.3315` n `8`; equity avg `0.6266` n `170`; fx avg `-0.045` n `6`; index avg `0.0239` n `27`; metal avg `0.2187` n `21`; unknown avg `0.0696` n `1230`
- 24h: commodity avg `1.0823` n `13`; crypto_alt avg `1.729` n `240`; crypto_major avg `0.7431` n `8`; equity avg `3.3198` n `170`; fx avg `-0.1625` n `6`; index avg `0.2914` n `27`; metal avg `0.2973` n `21`; unknown avg `1.9901` n `1081`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1777`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1017`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0648`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0617`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0544`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0451`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0418`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0315`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0303`, n `668`, weak_sample_signal
