# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T05:07:27.789721+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0272` n `13`; crypto_alt avg `-0.0561` n `239`; crypto_major avg `-0.0859` n `8`; equity avg `-0.1406` n `168`; fx avg `0.017` n `6`; index avg `-0.0038` n `27`; metal avg `-0.0401` n `21`; unknown avg `4.2224` n `1253`
- 1h: commodity avg `0.0155` n `13`; crypto_alt avg `-0.3237` n `239`; crypto_major avg `-0.3672` n `8`; equity avg `-0.2296` n `168`; fx avg `0.0176` n `6`; index avg `-0.0122` n `27`; metal avg `-0.0041` n `21`; unknown avg `5.8138` n `1257`
- 4h: commodity avg `0.3304` n `13`; crypto_alt avg `1.4688` n `239`; crypto_major avg `1.5718` n `8`; equity avg `0.0741` n `168`; fx avg `0.04` n `6`; index avg `0.0546` n `27`; metal avg `0.1486` n `21`; unknown avg `10.8287` n `1239`
- 24h: commodity avg `-0.3153` n `13`; crypto_alt avg `2.2385` n `239`; crypto_major avg `1.1302` n `8`; equity avg `1.7615` n `168`; fx avg `-0.1274` n `6`; index avg `0.2109` n `27`; metal avg `-0.4608` n `21`; unknown avg `57.5783` n `1043`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0545`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0529`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0498`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0456`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0454`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `-0.0408`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0391`, n `668`, weak_sample_signal
