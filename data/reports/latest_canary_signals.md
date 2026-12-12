# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T04:07:27.436547+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.009` n `13`; crypto_alt avg `0.2641` n `240`; crypto_major avg `0.2591` n `8`; equity avg `0.0485` n `169`; fx avg `-0.0031` n `6`; index avg `-0.0016` n `27`; metal avg `0.011` n `21`; unknown avg `-0.0809` n `1245`
- 1h: commodity avg `-0.034` n `13`; crypto_alt avg `0.3729` n `240`; crypto_major avg `0.268` n `8`; equity avg `0.0391` n `169`; fx avg `0.0127` n `6`; index avg `-0.0136` n `27`; metal avg `0.0122` n `21`; unknown avg `-0.2008` n `1243`
- 4h: commodity avg `-0.1222` n `13`; crypto_alt avg `-0.0158` n `240`; crypto_major avg `0.2727` n `8`; equity avg `0.2421` n `169`; fx avg `0.0075` n `6`; index avg `-0.0056` n `27`; metal avg `0.027` n `21`; unknown avg `-0.3239` n `1249`
- 24h: commodity avg `-1.151` n `13`; crypto_alt avg `1.3027` n `240`; crypto_major avg `0.6168` n `8`; equity avg `2.0461` n `169`; fx avg `-0.0826` n `6`; index avg `0.2496` n `27`; metal avg `0.7377` n `21`; unknown avg `479.442` n `950`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1719`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.112`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1114`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0939`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
