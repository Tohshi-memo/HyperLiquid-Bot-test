# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T04:22:29.745969+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0151` n `13`; crypto_alt avg `0.0375` n `240`; crypto_major avg `0.1948` n `8`; equity avg `0.0577` n `196`; fx avg `0.0093` n `6`; index avg `0.0002` n `27`; metal avg `0.0487` n `21`; unknown avg `-0.0021` n `1366`
- 1h: commodity avg `-0.0654` n `13`; crypto_alt avg `-0.1384` n `240`; crypto_major avg `0.2912` n `8`; equity avg `-0.0081` n `196`; fx avg `0.0094` n `6`; index avg `-0.0082` n `27`; metal avg `0.0849` n `21`; unknown avg `0.5735` n `1329`
- 4h: commodity avg `-0.1193` n `13`; crypto_alt avg `-0.1846` n `240`; crypto_major avg `0.2388` n `8`; equity avg `-0.2406` n `196`; fx avg `0.0735` n `6`; index avg `-0.0495` n `27`; metal avg `0.2268` n `21`; unknown avg `-0.0388` n `1326`
- 24h: commodity avg `-0.7539` n `13`; crypto_alt avg `0.9153` n `240`; crypto_major avg `1.2524` n `8`; equity avg `2.0119` n `196`; fx avg `0.0105` n `6`; index avg `0.165` n `27`; metal avg `0.7092` n `21`; unknown avg `3.7822` n `1094`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.127`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1125`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0718`, n `668`, weak_sample_signal
