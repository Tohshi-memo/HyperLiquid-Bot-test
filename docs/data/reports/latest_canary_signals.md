# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T23:52:29.328974+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0095` n `13`; crypto_alt avg `0.0913` n `240`; crypto_major avg `0.0344` n `8`; equity avg `0.0096` n `198`; fx avg `-0.005` n `6`; index avg `-0.0012` n `27`; metal avg `-0.0004` n `21`; unknown avg `0.2233` n `1370`
- 1h: commodity avg `-0.0041` n `13`; crypto_alt avg `0.4574` n `240`; crypto_major avg `0.0941` n `8`; equity avg `0.0537` n `198`; fx avg `-0.004` n `6`; index avg `0.004` n `27`; metal avg `0.0115` n `21`; unknown avg `3.191` n `1314`
- 4h: commodity avg `0.0077` n `13`; crypto_alt avg `0.7413` n `240`; crypto_major avg `0.6727` n `8`; equity avg `0.1151` n `198`; fx avg `0.0249` n `6`; index avg `0.0152` n `27`; metal avg `0.0166` n `21`; unknown avg `21.2437` n `1154`
- 24h: commodity avg `0.0599` n `13`; crypto_alt avg `0.0637` n `240`; crypto_major avg `0.5366` n `8`; equity avg `-0.3388` n `198`; fx avg `-0.0149` n `6`; index avg `-0.043` n `27`; metal avg `0.0892` n `21`; unknown avg `23.587` n `1086`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1148`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0777`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.076`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0738`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
