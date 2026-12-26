# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T21:37:29.596589+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0027` n `13`; crypto_alt avg `-0.2295` n `240`; crypto_major avg `-0.2258` n `8`; equity avg `-0.0187` n `206`; fx avg `0.0` n `6`; index avg `-0.0013` n `27`; metal avg `-0.0021` n `21`; unknown avg `41.5446` n `1369`
- 1h: commodity avg `-0.0368` n `13`; crypto_alt avg `-0.6499` n `240`; crypto_major avg `-0.537` n `8`; equity avg `-0.0771` n `206`; fx avg `-0.0019` n `6`; index avg `-0.0046` n `27`; metal avg `-0.0038` n `21`; unknown avg `0.7169` n `1269`
- 4h: commodity avg `0.004` n `13`; crypto_alt avg `-0.4383` n `240`; crypto_major avg `-0.3861` n `8`; equity avg `0.115` n `206`; fx avg `-0.0158` n `6`; index avg `-0.0001` n `27`; metal avg `-0.0086` n `21`; unknown avg `3.8758` n `1205`
- 24h: commodity avg `-0.1196` n `13`; crypto_alt avg `-1.1459` n `240`; crypto_major avg `-1.3231` n `8`; equity avg `-0.0205` n `203`; fx avg `0.0299` n `6`; index avg `-0.0133` n `27`; metal avg `-0.0287` n `21`; unknown avg `111.4715` n `1041`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1167`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
