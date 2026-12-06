# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T17:07:27.749921+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0034` n `13`; crypto_alt avg `-0.0477` n `240`; crypto_major avg `0.1192` n `8`; equity avg `0.0167` n `169`; fx avg `0.0036` n `6`; index avg `-0.0075` n `27`; metal avg `0.0052` n `21`; unknown avg `-0.1116` n `1233`
- 1h: commodity avg `-0.0002` n `13`; crypto_alt avg `-0.056` n `240`; crypto_major avg `0.3372` n `8`; equity avg `0.1112` n `169`; fx avg `0.008` n `6`; index avg `0.0213` n `27`; metal avg `0.0249` n `21`; unknown avg `53.7727` n `1225`
- 4h: commodity avg `-0.0514` n `13`; crypto_alt avg `0.4623` n `240`; crypto_major avg `0.2696` n `8`; equity avg `0.8766` n `169`; fx avg `0.0049` n `6`; index avg `0.1285` n `27`; metal avg `0.0706` n `21`; unknown avg `376.71` n `1221`
- 24h: commodity avg `0.14` n `13`; crypto_alt avg `6.7343` n `240`; crypto_major avg `8.4539` n `8`; equity avg `2.1367` n `169`; fx avg `0.0455` n `6`; index avg `0.1512` n `27`; metal avg `0.1596` n `21`; unknown avg `136.5576` n `1061`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1518`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1334`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1213`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1071`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0986`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
