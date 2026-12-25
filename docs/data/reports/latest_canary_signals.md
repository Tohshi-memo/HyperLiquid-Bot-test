# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T21:37:27.025345+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0069` n `13`; crypto_alt avg `0.2315` n `240`; crypto_major avg `0.5307` n `8`; equity avg `0.0563` n `198`; fx avg `0.0022` n `6`; index avg `0.0031` n `27`; metal avg `0.0101` n `21`; unknown avg `51.8758` n `1370`
- 1h: commodity avg `0.0086` n `13`; crypto_alt avg `0.3473` n `240`; crypto_major avg `0.5236` n `8`; equity avg `0.0663` n `198`; fx avg `0.0155` n `6`; index avg `0.0064` n `27`; metal avg `0.0086` n `21`; unknown avg `203.3674` n `1206`
- 4h: commodity avg `-0.0245` n `13`; crypto_alt avg `0.5936` n `240`; crypto_major avg `0.8048` n `8`; equity avg `0.0785` n `198`; fx avg `0.0079` n `6`; index avg `0.013` n `27`; metal avg `0.005` n `21`; unknown avg `217.0419` n `1194`
- 24h: commodity avg `0.125` n `13`; crypto_alt avg `0.8541` n `240`; crypto_major avg `1.7134` n `8`; equity avg `-0.0981` n `198`; fx avg `-0.0214` n `6`; index avg `-0.0383` n `27`; metal avg `0.1029` n `21`; unknown avg `237.4371` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1121`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0759`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
