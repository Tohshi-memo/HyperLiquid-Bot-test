# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T01:37:27.933538+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0037` n `13`; crypto_alt avg `0.3208` n `240`; crypto_major avg `0.2673` n `8`; equity avg `0.3563` n `168`; fx avg `0.0099` n `6`; index avg `0.0402` n `27`; metal avg `0.0093` n `21`; unknown avg `-0.0351` n `1267`
- 1h: commodity avg `-0.009` n `13`; crypto_alt avg `0.2741` n `240`; crypto_major avg `0.317` n `8`; equity avg `0.8278` n `168`; fx avg `-0.0259` n `6`; index avg `0.0962` n `27`; metal avg `0.1027` n `21`; unknown avg `3.4247` n `1257`
- 4h: commodity avg `-0.0613` n `13`; crypto_alt avg `-0.1262` n `240`; crypto_major avg `-0.3729` n `8`; equity avg `0.5078` n `168`; fx avg `-0.0801` n `6`; index avg `0.0663` n `27`; metal avg `-0.0843` n `21`; unknown avg `25.0299` n `1165`
- 24h: commodity avg `0.0476` n `13`; crypto_alt avg `0.0092` n `240`; crypto_major avg `-1.0651` n `8`; equity avg `0.7291` n `168`; fx avg `-0.1251` n `6`; index avg `0.0048` n `27`; metal avg `0.8934` n `21`; unknown avg `231.0271` n `986`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0575`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.051`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0502`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.049`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0448`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0443`, n `668`, weak_sample_signal
