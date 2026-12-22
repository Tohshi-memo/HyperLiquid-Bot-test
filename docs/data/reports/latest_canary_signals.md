# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T05:07:34.126481+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0018` n `13`; crypto_alt avg `-0.2238` n `240`; crypto_major avg `-0.1557` n `8`; equity avg `-0.0664` n `188`; fx avg `0.0042` n `6`; index avg `-0.0004` n `27`; metal avg `0.0039` n `21`; unknown avg `-0.0746` n `1274`
- 1h: commodity avg `0.0079` n `13`; crypto_alt avg `-0.4789` n `240`; crypto_major avg `-0.4249` n `8`; equity avg `-0.2302` n `188`; fx avg `-0.0172` n `6`; index avg `-0.0239` n `27`; metal avg `-0.0723` n `21`; unknown avg `3.1553` n `1268`
- 4h: commodity avg `-0.0867` n `13`; crypto_alt avg `0.5234` n `240`; crypto_major avg `0.8265` n `8`; equity avg `-0.6141` n `188`; fx avg `0.0144` n `6`; index avg `-0.0534` n `27`; metal avg `-0.1304` n `21`; unknown avg `1.141` n `1248`
- 24h: commodity avg `0.1261` n `13`; crypto_alt avg `-2.3427` n `240`; crypto_major avg `-1.1729` n `8`; equity avg `-1.8554` n `187`; fx avg `0.0701` n `6`; index avg `-0.1782` n `27`; metal avg `-0.6129` n `21`; unknown avg `0.8953` n `800`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1033`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0748`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0576`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0569`, n `668`, weak_sample_signal
