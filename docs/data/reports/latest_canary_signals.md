# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T23:52:37.437079+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0101` n `13`; crypto_alt avg `0.1272` n `240`; crypto_major avg `0.0981` n `8`; equity avg `0.0533` n `196`; fx avg `0.0021` n `6`; index avg `0.0053` n `27`; metal avg `-0.0352` n `21`; unknown avg `0.6757` n `1366`
- 1h: commodity avg `-0.05` n `13`; crypto_alt avg `0.3308` n `240`; crypto_major avg `0.4075` n `8`; equity avg `0.115` n `196`; fx avg `0.0004` n `6`; index avg `-0.0021` n `27`; metal avg `-0.0336` n `21`; unknown avg `0.2936` n `1346`
- 4h: commodity avg `-0.0409` n `13`; crypto_alt avg `0.2781` n `240`; crypto_major avg `0.08` n `8`; equity avg `0.6518` n `196`; fx avg `-0.0052` n `6`; index avg `0.0888` n `27`; metal avg `0.0954` n `21`; unknown avg `47.4757` n `1162`
- 24h: commodity avg `-0.7821` n `13`; crypto_alt avg `-0.2541` n `240`; crypto_major avg `-1.2988` n `8`; equity avg `1.4715` n `196`; fx avg `-0.0767` n `6`; index avg `0.1713` n `27`; metal avg `0.2621` n `21`; unknown avg `2.7201` n `1104`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1375`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1023`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1004`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0897`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0766`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
