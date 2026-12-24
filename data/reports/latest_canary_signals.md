# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T03:52:31.260962+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0359` n `13`; crypto_alt avg `-0.016` n `240`; crypto_major avg `0.0737` n `8`; equity avg `0.0251` n `196`; fx avg `-0.0161` n `6`; index avg `0.0049` n `27`; metal avg `-0.0089` n `21`; unknown avg `0.1415` n `1370`
- 1h: commodity avg `-0.0305` n `13`; crypto_alt avg `-0.122` n `240`; crypto_major avg `-0.1145` n `8`; equity avg `-0.2082` n `196`; fx avg `0.0221` n `6`; index avg `-0.022` n `27`; metal avg `0.0148` n `21`; unknown avg `1.3347` n `1351`
- 4h: commodity avg `-0.1153` n `13`; crypto_alt avg `-0.2171` n `240`; crypto_major avg `0.039` n `8`; equity avg `-0.4276` n `196`; fx avg `0.0289` n `6`; index avg `-0.068` n `27`; metal avg `0.1949` n `21`; unknown avg `0.3799` n `1336`
- 24h: commodity avg `-0.728` n `13`; crypto_alt avg `1.2789` n `240`; crypto_major avg `1.0531` n `8`; equity avg `1.9659` n `196`; fx avg `-0.0192` n `6`; index avg `0.1663` n `27`; metal avg `0.6182` n `21`; unknown avg `3.1926` n `1102`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1279`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0773`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0704`, n `668`, weak_sample_signal
