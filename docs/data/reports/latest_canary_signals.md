# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T16:37:43.574974+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.003` n `13`; crypto_alt avg `-0.0869` n `240`; crypto_major avg `-0.1289` n `8`; equity avg `-0.0509` n `203`; fx avg `0.0003` n `6`; index avg `0.0003` n `27`; metal avg `-0.0046` n `21`; unknown avg `0.0551` n `1365`
- 1h: commodity avg `0.0187` n `13`; crypto_alt avg `-0.0663` n `240`; crypto_major avg `0.0144` n `8`; equity avg `0.0146` n `203`; fx avg `0.0049` n `6`; index avg `0.0025` n `27`; metal avg `-0.0043` n `21`; unknown avg `6.5632` n `1333`
- 4h: commodity avg `0.0102` n `13`; crypto_alt avg `0.0265` n `240`; crypto_major avg `0.2931` n `8`; equity avg `0.1007` n `203`; fx avg `0.0208` n `6`; index avg `-0.0087` n `27`; metal avg `0.0119` n `21`; unknown avg `0.2355` n `1325`
- 24h: commodity avg `-0.1397` n `13`; crypto_alt avg `-0.1879` n `240`; crypto_major avg `-0.3381` n `8`; equity avg `-0.0374` n `203`; fx avg `0.0464` n `6`; index avg `0.0024` n `27`; metal avg `-0.0287` n `21`; unknown avg `112.7613` n `1037`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.116`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0977`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0681`, n `668`, weak_sample_signal
