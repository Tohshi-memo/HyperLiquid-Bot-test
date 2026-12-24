# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T12:37:28.838242+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0341` n `13`; crypto_alt avg `0.1425` n `240`; crypto_major avg `0.0515` n `8`; equity avg `-0.0089` n `198`; fx avg `0.0006` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0164` n `21`; unknown avg `0.8023` n `1368`
- 1h: commodity avg `-0.0894` n `13`; crypto_alt avg `0.208` n `240`; crypto_major avg `-0.0077` n `8`; equity avg `-0.121` n `198`; fx avg `0.0255` n `6`; index avg `-0.0085` n `27`; metal avg `-0.0828` n `21`; unknown avg `1.8367` n `1338`
- 4h: commodity avg `0.019` n `13`; crypto_alt avg `0.2249` n `240`; crypto_major avg `-0.3059` n `8`; equity avg `0.1185` n `198`; fx avg `0.0257` n `6`; index avg `0.0184` n `27`; metal avg `-0.1594` n `21`; unknown avg `257.3805` n `1338`
- 24h: commodity avg `-0.5146` n `13`; crypto_alt avg `2.1545` n `240`; crypto_major avg `2.1137` n `8`; equity avg `2.0762` n `197`; fx avg `0.0253` n `6`; index avg `0.1317` n `27`; metal avg `0.5625` n `21`; unknown avg `25.4814` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1256`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.124`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1031`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0994`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0937`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
