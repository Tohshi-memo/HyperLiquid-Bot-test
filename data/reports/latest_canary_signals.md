# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T18:07:28.304907+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0073` n `13`; crypto_alt avg `0.0587` n `240`; crypto_major avg `0.0025` n `8`; equity avg `0.0367` n `169`; fx avg `0.0016` n `6`; index avg `0.0045` n `27`; metal avg `0.002` n `21`; unknown avg `0.0347` n `1263`
- 1h: commodity avg `-0.016` n `13`; crypto_alt avg `0.2124` n `240`; crypto_major avg `0.465` n `8`; equity avg `0.0851` n `169`; fx avg `0.0059` n `6`; index avg `0.0048` n `27`; metal avg `0.0091` n `21`; unknown avg `1.7602` n `1263`
- 4h: commodity avg `-0.0018` n `13`; crypto_alt avg `-0.2258` n `240`; crypto_major avg `0.1965` n `8`; equity avg `-0.0189` n `169`; fx avg `-0.0062` n `6`; index avg `-0.0083` n `27`; metal avg `0.0077` n `21`; unknown avg `0.6131` n `1203`
- 24h: commodity avg `-0.0052` n `13`; crypto_alt avg `-0.0727` n `240`; crypto_major avg `0.6642` n `8`; equity avg `0.1796` n `169`; fx avg `0.0021` n `6`; index avg `0.0212` n `27`; metal avg `0.0282` n `21`; unknown avg `4.4754` n `1060`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.149`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1466`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1344`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1147`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1054`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.1001`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
