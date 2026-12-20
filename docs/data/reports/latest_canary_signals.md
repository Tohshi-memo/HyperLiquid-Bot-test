# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T23:07:29.629440+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2556` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0465` n `13`; crypto_alt avg `0.6272` n `240`; crypto_major avg `0.6545` n `8`; equity avg `0.4204` n `170`; fx avg `-0.0163` n `6`; index avg `0.0529` n `27`; metal avg `0.1578` n `21`; unknown avg `0.1401` n `1247`
- 1h: commodity avg `-0.0636` n `13`; crypto_alt avg `-0.3731` n `240`; crypto_major avg `-0.3803` n `8`; equity avg `0.1625` n `170`; fx avg `-0.0097` n `6`; index avg `0.0262` n `27`; metal avg `0.1484` n `21`; unknown avg `0.6444` n `1249`
- 4h: commodity avg `-0.0885` n `13`; crypto_alt avg `-1.4034` n `240`; crypto_major avg `-1.2328` n `8`; equity avg `0.0705` n `170`; fx avg `-0.0549` n `6`; index avg `0.0228` n `27`; metal avg `0.1442` n `21`; unknown avg `223.1517` n `1083`
- 24h: commodity avg `-0.0917` n `13`; crypto_alt avg `-2.5957` n `240`; crypto_major avg `-1.4885` n `8`; equity avg `-0.2692` n `170`; fx avg `-0.0572` n `6`; index avg `0.0037` n `27`; metal avg `0.1379` n `21`; unknown avg `0.6912` n `1006`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1114`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0707`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0703`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0569`, n `668`, weak_sample_signal
