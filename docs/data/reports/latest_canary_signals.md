# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T17:07:33.677311+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0082` n `13`; crypto_alt avg `0.0102` n `240`; crypto_major avg `0.0472` n `8`; equity avg `0.0379` n `198`; fx avg `-0.0005` n `6`; index avg `0.0028` n `27`; metal avg `-0.0017` n `21`; unknown avg `0.3407` n `1356`
- 1h: commodity avg `0.0032` n `13`; crypto_alt avg `0.2379` n `240`; crypto_major avg `0.2568` n `8`; equity avg `0.0762` n `198`; fx avg `-0.0018` n `6`; index avg `0.005` n `27`; metal avg `0.0159` n `21`; unknown avg `3.8098` n `1354`
- 4h: commodity avg `0.0425` n `13`; crypto_alt avg `-0.8552` n `240`; crypto_major avg `-0.7459` n `8`; equity avg `-0.1653` n `198`; fx avg `0.0003` n `6`; index avg `-0.0278` n `27`; metal avg `0.0398` n `21`; unknown avg `2.1862` n `1342`
- 24h: commodity avg `0.0121` n `13`; crypto_alt avg `-0.8763` n `240`; crypto_major avg `-0.7857` n `8`; equity avg `-0.8037` n `198`; fx avg `-0.0376` n `6`; index avg `-0.1234` n `27`; metal avg `0.1069` n `21`; unknown avg `8.1487` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1092`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0883`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0847`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0759`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.075`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
