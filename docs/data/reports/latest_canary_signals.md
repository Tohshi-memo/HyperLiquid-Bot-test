# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T06:07:39.450983+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0232` n `13`; crypto_alt avg `0.0541` n `240`; crypto_major avg `0.1921` n `8`; equity avg `-0.0131` n `206`; fx avg `-0.0031` n `6`; index avg `-0.0081` n `27`; metal avg `-0.0493` n `21`; unknown avg `0.9809` n `1469`
- 1h: commodity avg `-0.0064` n `13`; crypto_alt avg `-0.269` n `240`; crypto_major avg `0.074` n `8`; equity avg `-0.0456` n `206`; fx avg `-0.0322` n `6`; index avg `-0.0166` n `27`; metal avg `-0.1545` n `21`; unknown avg `1.325` n `1467`
- 4h: commodity avg `0.1573` n `13`; crypto_alt avg `0.6918` n `240`; crypto_major avg `0.9916` n `8`; equity avg `0.2078` n `206`; fx avg `-0.0529` n `6`; index avg `0.0171` n `27`; metal avg `1.106` n `21`; unknown avg `1.5519` n `1443`
- 24h: commodity avg `0.3093` n `13`; crypto_alt avg `2.907` n `240`; crypto_major avg `3.4118` n `8`; equity avg `-0.8082` n `206`; fx avg `-0.1949` n `6`; index avg `-0.176` n `27`; metal avg `0.8533` n `21`; unknown avg `160.0659` n `1098`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1741`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1675`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.139`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1333`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1114`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1108`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1084`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1061`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1037`, n `668`, weak_sample_signal
