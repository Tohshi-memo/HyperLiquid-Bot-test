# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T08:22:28.405941+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.019` n `13`; crypto_alt avg `-0.1157` n `240`; crypto_major avg `-0.0451` n `8`; equity avg `0.0245` n `169`; fx avg `0.0131` n `6`; index avg `0.0093` n `27`; metal avg `-0.0522` n `21`; unknown avg `0.2953` n `1280`
- 1h: commodity avg `-0.0436` n `13`; crypto_alt avg `0.2358` n `240`; crypto_major avg `0.4117` n `8`; equity avg `0.0383` n `169`; fx avg `0.0061` n `6`; index avg `0.0271` n `27`; metal avg `-0.114` n `21`; unknown avg `0.2304` n `1226`
- 4h: commodity avg `-0.0357` n `13`; crypto_alt avg `-0.6923` n `240`; crypto_major avg `-0.6408` n `8`; equity avg `0.0507` n `169`; fx avg `-0.0053` n `6`; index avg `-0.0308` n `27`; metal avg `-0.2115` n `21`; unknown avg `0.7343` n `1194`
- 24h: commodity avg `-0.1159` n `13`; crypto_alt avg `2.1127` n `240`; crypto_major avg `2.3542` n `8`; equity avg `0.4351` n `169`; fx avg `0.1045` n `6`; index avg `-0.0781` n `27`; metal avg `-0.2424` n `21`; unknown avg `45.4512` n `1120`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1703`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1555`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1549`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1297`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1296`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.123`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1201`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1158`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
