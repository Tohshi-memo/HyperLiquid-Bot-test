# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T19:37:39.919502+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0281` n `13`; crypto_alt avg `-0.0135` n `240`; crypto_major avg `0.0347` n `8`; equity avg `0.1014` n `169`; fx avg `-0.0083` n `6`; index avg `0.0074` n `27`; metal avg `0.0036` n `21`; unknown avg `1.8201` n `1273`
- 1h: commodity avg `-0.1619` n `13`; crypto_alt avg `-0.4886` n `240`; crypto_major avg `-0.3446` n `8`; equity avg `-0.4784` n `169`; fx avg `-0.0027` n `6`; index avg `-0.0466` n `27`; metal avg `-0.0706` n `21`; unknown avg `2.2491` n `1257`
- 4h: commodity avg `-0.0081` n `13`; crypto_alt avg `0.6115` n `240`; crypto_major avg `0.5338` n `8`; equity avg `0.191` n `169`; fx avg `-0.0358` n `6`; index avg `0.0693` n `27`; metal avg `0.1995` n `21`; unknown avg `3.5807` n `1247`
- 24h: commodity avg `-1.426` n `13`; crypto_alt avg `-0.8371` n `240`; crypto_major avg `-2.1781` n `8`; equity avg `-0.0455` n `169`; fx avg `-0.0512` n `6`; index avg `0.0228` n `27`; metal avg `-0.0075` n `21`; unknown avg `167.8094` n `998`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1811`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1217`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.118`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1093`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1074`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1058`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
