# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T21:37:30.582840+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0063` n `13`; crypto_alt avg `0.0356` n `240`; crypto_major avg `-0.0764` n `8`; equity avg `-0.0052` n `206`; fx avg `0.0031` n `6`; index avg `-0.0008` n `27`; metal avg `0.0349` n `21`; unknown avg `8.6239` n `1496`
- 1h: commodity avg `0.0149` n `13`; crypto_alt avg `0.2832` n `240`; crypto_major avg `0.0747` n `8`; equity avg `-0.1328` n `206`; fx avg `-0.0052` n `6`; index avg `-0.0143` n `27`; metal avg `0.0226` n `21`; unknown avg `1.4286` n `1308`
- 4h: commodity avg `-0.2508` n `13`; crypto_alt avg `-0.5967` n `240`; crypto_major avg `-0.9783` n `8`; equity avg `-0.4668` n `206`; fx avg `-0.036` n `6`; index avg `-0.0278` n `27`; metal avg `-0.0931` n `21`; unknown avg `1.0713` n `1194`
- 24h: commodity avg `-0.3189` n `13`; crypto_alt avg `0.378` n `240`; crypto_major avg `-1.8415` n `8`; equity avg `-1.1213` n `206`; fx avg `-0.2125` n `6`; index avg `-0.1024` n `27`; metal avg `-0.2233` n `21`; unknown avg `0.7059` n `1128`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1503`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1368`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1314`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1203`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.103`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.09`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
