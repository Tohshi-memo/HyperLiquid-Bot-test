# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T20:38:01.972341+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0074` n `13`; crypto_alt avg `0.1496` n `240`; crypto_major avg `0.1379` n `8`; equity avg `0.0196` n `170`; fx avg `-0.0023` n `6`; index avg `0.0031` n `27`; metal avg `0.004` n `21`; unknown avg `4.5068` n `1274`
- 1h: commodity avg `0.0018` n `13`; crypto_alt avg `-0.2719` n `240`; crypto_major avg `-0.1325` n `8`; equity avg `0.0231` n `170`; fx avg `-0.0023` n `6`; index avg `0.0061` n `27`; metal avg `0.0039` n `21`; unknown avg `5.3049` n `1236`
- 4h: commodity avg `-0.0019` n `13`; crypto_alt avg `-0.8453` n `240`; crypto_major avg `-0.4583` n `8`; equity avg `-0.1019` n `170`; fx avg `-0.0013` n `6`; index avg `-0.0082` n `27`; metal avg `-0.0071` n `21`; unknown avg `5.8099` n `1204`
- 24h: commodity avg `-0.1161` n `13`; crypto_alt avg `1.5035` n `240`; crypto_major avg `2.6972` n `8`; equity avg `0.6991` n `170`; fx avg `0.0368` n `6`; index avg `0.004` n `27`; metal avg `0.0691` n `21`; unknown avg `27.6783` n `891`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1167`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0691`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0642`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
