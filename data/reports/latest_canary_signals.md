# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T08:37:31.460306+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.08` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0275` n `13`; crypto_alt avg `0.0289` n `240`; crypto_major avg `0.1361` n `8`; equity avg `0.0639` n `169`; fx avg `-0.0018` n `6`; index avg `0.0106` n `27`; metal avg `0.0077` n `21`; unknown avg `1.3305` n `1271`
- 1h: commodity avg `0.0087` n `13`; crypto_alt avg `0.1921` n `240`; crypto_major avg `0.2295` n `8`; equity avg `0.0587` n `169`; fx avg `-0.0167` n `6`; index avg `0.0117` n `27`; metal avg `0.0056` n `21`; unknown avg `0.599` n `1219`
- 4h: commodity avg `0.0588` n `13`; crypto_alt avg `0.6762` n `240`; crypto_major avg `1.2012` n `8`; equity avg `0.2782` n `169`; fx avg `-0.0008` n `6`; index avg `0.0272` n `27`; metal avg `-0.0194` n `21`; unknown avg `3.0666` n `1198`
- 24h: commodity avg `-0.5187` n `13`; crypto_alt avg `-9.6407` n `240`; crypto_major avg `-9.4637` n `8`; equity avg `-0.8917` n `169`; fx avg `-0.0354` n `6`; index avg `-0.0935` n `27`; metal avg `1.0158` n `21`; unknown avg `15.6113` n `1041`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1058`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0713`, n `668`, weak_sample_signal
