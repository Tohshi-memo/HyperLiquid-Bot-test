# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T01:22:27.288380+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.034` n `13`; crypto_alt avg `0.1116` n `240`; crypto_major avg `0.0807` n `8`; equity avg `0.1963` n `169`; fx avg `0.0113` n `6`; index avg `0.0662` n `27`; metal avg `0.1219` n `21`; unknown avg `0.1612` n `1268`
- 1h: commodity avg `-0.0086` n `13`; crypto_alt avg `-0.1966` n `240`; crypto_major avg `-0.4652` n `8`; equity avg `-0.0599` n `169`; fx avg `0.0191` n `6`; index avg `-0.0075` n `27`; metal avg `0.0613` n `21`; unknown avg `0.4131` n `1258`
- 4h: commodity avg `-0.1054` n `13`; crypto_alt avg `-0.4976` n `240`; crypto_major avg `-0.7798` n `8`; equity avg `0.1141` n `169`; fx avg `0.0019` n `6`; index avg `-0.0268` n `27`; metal avg `0.0856` n `21`; unknown avg `16.0076` n `1232`
- 24h: commodity avg `-0.9516` n `13`; crypto_alt avg `0.3978` n `240`; crypto_major avg `-1.0638` n `8`; equity avg `1.0454` n `169`; fx avg `-0.0012` n `6`; index avg `-0.1383` n `27`; metal avg `-0.2221` n `21`; unknown avg `16.5317` n `1003`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1648`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1306`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1266`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1056`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
