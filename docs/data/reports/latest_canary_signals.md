# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T04:37:30.061593+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0063` n `13`; crypto_alt avg `0.09` n `240`; crypto_major avg `-0.1941` n `8`; equity avg `-0.0246` n `206`; fx avg `0.01` n `6`; index avg `-0.0067` n `27`; metal avg `0.0594` n `21`; unknown avg `0.304` n `1507`
- 1h: commodity avg `0.0305` n `13`; crypto_alt avg `0.2009` n `240`; crypto_major avg `0.0375` n `8`; equity avg `-0.0502` n `206`; fx avg `0.0109` n `6`; index avg `-0.0088` n `27`; metal avg `0.1014` n `21`; unknown avg `-0.0884` n `1463`
- 4h: commodity avg `0.4768` n `13`; crypto_alt avg `1.082` n `240`; crypto_major avg `1.213` n `8`; equity avg `0.261` n `206`; fx avg `-0.0584` n `6`; index avg `0.0533` n `27`; metal avg `1.5149` n `21`; unknown avg `1.9008` n `1441`
- 24h: commodity avg `0.1783` n `13`; crypto_alt avg `4.3779` n `240`; crypto_major avg `4.5116` n `8`; equity avg `-0.287` n `206`; fx avg `-0.1762` n `6`; index avg `-0.1244` n `27`; metal avg `1.3565` n `21`; unknown avg `149.3245` n `1102`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.175`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1679`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1382`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1333`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.118`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1154`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1086`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1061`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0995`, n `668`, weak_sample_signal
