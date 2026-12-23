# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T22:37:27.679342+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0457` n `13`; crypto_alt avg `0.2065` n `240`; crypto_major avg `0.0729` n `8`; equity avg `0.0463` n `196`; fx avg `0.0015` n `6`; index avg `0.0013` n `27`; metal avg `-0.0044` n `21`; unknown avg `-0.1841` n `1368`
- 1h: commodity avg `0.0102` n `13`; crypto_alt avg `0.6007` n `240`; crypto_major avg `0.6148` n `8`; equity avg `0.0962` n `196`; fx avg `-0.0026` n `6`; index avg `0.0274` n `27`; metal avg `0.0254` n `21`; unknown avg `0.2356` n `1342`
- 4h: commodity avg `0.0328` n `13`; crypto_alt avg `0.4952` n `240`; crypto_major avg `0.2965` n `8`; equity avg `0.958` n `196`; fx avg `-0.0026` n `6`; index avg `0.1314` n `27`; metal avg `0.1818` n `21`; unknown avg `1.1497` n `1164`
- 24h: commodity avg `-0.7952` n `13`; crypto_alt avg `-0.7654` n `240`; crypto_major avg `-1.6994` n `8`; equity avg `1.5201` n `196`; fx avg `-0.0627` n `6`; index avg `0.2019` n `27`; metal avg `0.3302` n `21`; unknown avg `2.0729` n `1106`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1455`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1009`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0909`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.076`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
