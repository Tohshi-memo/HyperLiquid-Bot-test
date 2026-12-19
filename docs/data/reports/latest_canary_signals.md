# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T17:07:27.806286+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0002` n `13`; crypto_alt avg `-0.1299` n `240`; crypto_major avg `-0.1091` n `8`; equity avg `-0.0196` n `170`; fx avg `0.0059` n `6`; index avg `-0.0034` n `27`; metal avg `-0.0016` n `21`; unknown avg `6.6253` n `1274`
- 1h: commodity avg `0.01` n `13`; crypto_alt avg `-0.2077` n `240`; crypto_major avg `-0.1132` n `8`; equity avg `0.0013` n `170`; fx avg `0.0049` n `6`; index avg `-0.0052` n `27`; metal avg `-0.0099` n `21`; unknown avg `2.4039` n `1272`
- 4h: commodity avg `0.0134` n `13`; crypto_alt avg `-0.2277` n `240`; crypto_major avg `-0.1592` n `8`; equity avg `-0.0111` n `170`; fx avg `0.0217` n `6`; index avg `-0.0105` n `27`; metal avg `-0.0151` n `21`; unknown avg `0.3841` n `1248`
- 24h: commodity avg `-0.1188` n `13`; crypto_alt avg `2.4045` n `240`; crypto_major avg `3.5214` n `8`; equity avg `1.0406` n `170`; fx avg `0.0448` n `6`; index avg `0.0035` n `27`; metal avg `0.1217` n `21`; unknown avg `25.7961` n `947`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1151`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0791`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0687`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
