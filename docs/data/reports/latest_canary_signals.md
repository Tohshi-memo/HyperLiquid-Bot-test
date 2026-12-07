# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T09:07:28.316241+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0186` n `13`; crypto_alt avg `0.1464` n `240`; crypto_major avg `0.1056` n `8`; equity avg `0.0494` n `169`; fx avg `0.0055` n `6`; index avg `0.0178` n `27`; metal avg `0.0204` n `21`; unknown avg `1.0297` n `1252`
- 1h: commodity avg `0.0472` n `13`; crypto_alt avg `0.6039` n `240`; crypto_major avg `0.8616` n `8`; equity avg `0.0741` n `169`; fx avg `0.0217` n `6`; index avg `0.008` n `27`; metal avg `0.0625` n `21`; unknown avg `189.4652` n `1080`
- 4h: commodity avg `-0.0425` n `13`; crypto_alt avg `0.9992` n `240`; crypto_major avg `1.3616` n `8`; equity avg `0.2124` n `169`; fx avg `0.0094` n `6`; index avg `0.0278` n `27`; metal avg `0.1594` n `21`; unknown avg `194.213` n `1054`
- 24h: commodity avg `0.1939` n `13`; crypto_alt avg `5.324` n `240`; crypto_major avg `6.8008` n `8`; equity avg `0.1935` n `169`; fx avg `-0.0862` n `6`; index avg `0.0766` n `27`; metal avg `0.1592` n `21`; unknown avg `2.1017` n `955`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1674`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1349`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1289`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1116`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1078`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0984`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
