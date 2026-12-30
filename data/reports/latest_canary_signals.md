# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T02:37:36.390978+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0031` n `13`; crypto_alt avg `-0.1766` n `240`; crypto_major avg `-0.3856` n `8`; equity avg `-0.0443` n `206`; fx avg `-0.0031` n `6`; index avg `0.0014` n `27`; metal avg `-0.0015` n `21`; unknown avg `4.9105` n `1510`
- 1h: commodity avg `-0.0701` n `13`; crypto_alt avg `-0.2594` n `240`; crypto_major avg `-0.46` n `8`; equity avg `-0.1433` n `206`; fx avg `0.007` n `6`; index avg `-0.0104` n `27`; metal avg `0.0066` n `21`; unknown avg `169.1743` n `1482`
- 4h: commodity avg `-0.153` n `13`; crypto_alt avg `-0.0862` n `240`; crypto_major avg `-0.1067` n `8`; equity avg `0.2487` n `206`; fx avg `0.0471` n `6`; index avg `0.048` n `27`; metal avg `-0.0179` n `21`; unknown avg `11.6021` n `1446`
- 24h: commodity avg `-0.616` n `13`; crypto_alt avg `-0.869` n `240`; crypto_major avg `-2.5268` n `8`; equity avg `-1.353` n `206`; fx avg `-0.095` n `6`; index avg `-0.0867` n `27`; metal avg `-0.4365` n `21`; unknown avg `1.0874` n `1094`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1488`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1337`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1298`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1181`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1038`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
