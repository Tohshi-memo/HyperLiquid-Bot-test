# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T13:22:31.712875+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.1279` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0311` n `13`; crypto_alt avg `-0.3775` n `240`; crypto_major avg `-0.4792` n `8`; equity avg `-0.0552` n `198`; fx avg `-0.0008` n `6`; index avg `-0.007` n `27`; metal avg `-0.0064` n `21`; unknown avg `-0.0423` n `1370`
- 1h: commodity avg `0.0607` n `13`; crypto_alt avg `-0.8765` n `240`; crypto_major avg `-1.1502` n `8`; equity avg `-0.1417` n `198`; fx avg `-0.0062` n `6`; index avg `-0.0223` n `27`; metal avg `-0.007` n `21`; unknown avg `6.1515` n `1349`
- 4h: commodity avg `0.2082` n `13`; crypto_alt avg `-0.6983` n `240`; crypto_major avg `-0.7253` n `8`; equity avg `-0.0073` n `198`; fx avg `-0.0409` n `6`; index avg `0.0074` n `27`; metal avg `0.0246` n `21`; unknown avg `3.788` n `1338`
- 24h: commodity avg `-0.0241` n `13`; crypto_alt avg `0.4294` n `240`; crypto_major avg `0.9266` n `8`; equity avg `0.1287` n `198`; fx avg `-0.0103` n `6`; index avg `-0.0406` n `27`; metal avg `0.0765` n `21`; unknown avg `2.846` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1209`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0708`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0621`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0586`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0578`, n `668`, weak_sample_signal
