# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T21:32:12.492823+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0053` n `13`; crypto_alt avg `0.0515` n `240`; crypto_major avg `0.0911` n `8`; equity avg `0.0451` n `196`; fx avg `0.0004` n `6`; index avg `0.0005` n `27`; metal avg `0.0063` n `21`; unknown avg `0.1658` n `1360`
- 1h: commodity avg `-0.0765` n `13`; crypto_alt avg `-0.1484` n `240`; crypto_major avg `-0.4202` n `8`; equity avg `0.3753` n `196`; fx avg `-0.018` n `6`; index avg `0.0417` n `27`; metal avg `0.0318` n `21`; unknown avg `4.7951` n `1184`
- 4h: commodity avg `0.0014` n `13`; crypto_alt avg `0.5565` n `240`; crypto_major avg `0.4642` n `8`; equity avg `1.3574` n `196`; fx avg `0.0157` n `6`; index avg `0.1294` n `27`; metal avg `0.1623` n `21`; unknown avg `2.2844` n `1172`
- 24h: commodity avg `-0.7784` n `13`; crypto_alt avg `-0.2084` n `240`; crypto_major avg `-1.3695` n `8`; equity avg `1.4845` n `195`; fx avg `-0.0701` n `6`; index avg `0.1826` n `27`; metal avg `0.3808` n `21`; unknown avg `2.9739` n `1106`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1379`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1024`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0999`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0952`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.075`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0693`, n `668`, weak_sample_signal
