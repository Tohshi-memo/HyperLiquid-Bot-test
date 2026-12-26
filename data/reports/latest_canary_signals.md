# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T13:07:28.676970+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0047` n `13`; crypto_alt avg `0.2396` n `240`; crypto_major avg `0.276` n `8`; equity avg `0.0415` n `198`; fx avg `0.0` n `6`; index avg `0.0038` n `27`; metal avg `0.0031` n `21`; unknown avg `0.3331` n `1358`
- 1h: commodity avg `-0.0015` n `13`; crypto_alt avg `0.0047` n `240`; crypto_major avg `0.086` n `8`; equity avg `0.0106` n `198`; fx avg `0.0008` n `6`; index avg `0.0032` n `27`; metal avg `0.0047` n `21`; unknown avg `3.9082` n `1356`
- 4h: commodity avg `0.0077` n `13`; crypto_alt avg `-0.0726` n `240`; crypto_major avg `0.3038` n `8`; equity avg `0.0352` n `198`; fx avg `-0.0031` n `6`; index avg `0.0032` n `27`; metal avg `0.0074` n `21`; unknown avg `12.4103` n `1336`
- 24h: commodity avg `-0.1173` n `13`; crypto_alt avg `-0.9409` n `240`; crypto_major avg `-1.1488` n `8`; equity avg `-0.1537` n `198`; fx avg `0.0292` n `6`; index avg `-0.018` n `27`; metal avg `0.0105` n `21`; unknown avg `246.5864` n `1048`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1184`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0706`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0688`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
