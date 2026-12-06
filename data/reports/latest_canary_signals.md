# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T06:07:26.665377+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0008` n `13`; crypto_alt avg `0.0133` n `240`; crypto_major avg `0.236` n `8`; equity avg `-0.0217` n `169`; fx avg `0.0` n `6`; index avg `-0.0077` n `27`; metal avg `0.0006` n `21`; unknown avg `0.0356` n `1233`
- 1h: commodity avg `-0.0059` n `13`; crypto_alt avg `-0.1853` n `240`; crypto_major avg `-0.0163` n `8`; equity avg `-0.002` n `169`; fx avg `0.0` n `6`; index avg `-0.0094` n `27`; metal avg `0.0068` n `21`; unknown avg `-0.1397` n `1233`
- 4h: commodity avg `0.0242` n `13`; crypto_alt avg `-0.4289` n `240`; crypto_major avg `0.4647` n `8`; equity avg `0.0225` n `169`; fx avg `0.0073` n `6`; index avg `0.0043` n `27`; metal avg `0.0091` n `21`; unknown avg `5.0304` n `1215`
- 24h: commodity avg `0.0767` n `13`; crypto_alt avg `-0.5021` n `240`; crypto_major avg `-0.1026` n `8`; equity avg `-0.1139` n `169`; fx avg `0.042` n `6`; index avg `-0.088` n `27`; metal avg `-0.0146` n `21`; unknown avg `251.9941` n `1043`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.128`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1007`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0972`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0961`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0764`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0688`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0687`, n `668`, weak_sample_signal
