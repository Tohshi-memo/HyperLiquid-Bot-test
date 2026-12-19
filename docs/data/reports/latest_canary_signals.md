# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T11:22:29.806537+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0011` n `13`; crypto_alt avg `0.0449` n `240`; crypto_major avg `0.0899` n `8`; equity avg `0.0116` n `170`; fx avg `0.0` n `6`; index avg `-0.0009` n `27`; metal avg `0.0003` n `21`; unknown avg `0.3347` n `1288`
- 1h: commodity avg `-0.0014` n `13`; crypto_alt avg `0.0298` n `240`; crypto_major avg `0.4136` n `8`; equity avg `0.0759` n `170`; fx avg `0.0` n `6`; index avg `-0.0028` n `27`; metal avg `-0.0011` n `21`; unknown avg `0.8523` n `1268`
- 4h: commodity avg `0.019` n `13`; crypto_alt avg `0.1296` n `240`; crypto_major avg `0.1989` n `8`; equity avg `-0.0387` n `170`; fx avg `-0.0175` n `6`; index avg `-0.0045` n `27`; metal avg `0.0117` n `21`; unknown avg `4.609` n `1162`
- 24h: commodity avg `0.0825` n `13`; crypto_alt avg `4.4561` n `240`; crypto_major avg `5.9059` n `8`; equity avg `3.117` n `170`; fx avg `-0.0782` n `6`; index avg `0.2319` n `27`; metal avg `0.2706` n `21`; unknown avg `8.7882` n `953`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.113`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0819`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0685`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
