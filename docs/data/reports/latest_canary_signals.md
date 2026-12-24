# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T22:07:39.017274+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0062` n `13`; crypto_alt avg `0.1634` n `240`; crypto_major avg `0.1359` n `8`; equity avg `0.0448` n `198`; fx avg `-0.0032` n `6`; index avg `-0.0003` n `27`; metal avg `-0.0021` n `21`; unknown avg `2.245` n `1342`
- 1h: commodity avg `-0.0059` n `13`; crypto_alt avg `0.3989` n `240`; crypto_major avg `0.4276` n `8`; equity avg `0.1467` n `198`; fx avg `0.0049` n `6`; index avg `0.0072` n `27`; metal avg `0.0068` n `21`; unknown avg `365.5838` n `1346`
- 4h: commodity avg `-0.0239` n `13`; crypto_alt avg `-0.464` n `240`; crypto_major avg `-0.667` n `8`; equity avg `-0.021` n `198`; fx avg `-0.0151` n `6`; index avg `-0.0101` n `27`; metal avg `0.0339` n `21`; unknown avg `0.5877` n `1188`
- 24h: commodity avg `-0.303` n `13`; crypto_alt avg `1.6324` n `240`; crypto_major avg `1.7074` n `8`; equity avg `0.2433` n `197`; fx avg `0.0787` n `6`; index avg `-0.0603` n `27`; metal avg `0.2362` n `21`; unknown avg `22.3262` n `1095`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1325`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1319`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1103`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0714`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0594`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0593`, n `668`, weak_sample_signal
