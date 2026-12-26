# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T01:37:32.170497+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0037` n `13`; crypto_alt avg `0.0597` n `240`; crypto_major avg `0.0842` n `8`; equity avg `0.0055` n `198`; fx avg `0.0025` n `6`; index avg `-0.0006` n `27`; metal avg `0.0021` n `21`; unknown avg `3.5584` n `1376`
- 1h: commodity avg `-0.0192` n `13`; crypto_alt avg `0.2903` n `240`; crypto_major avg `0.2174` n `8`; equity avg `-0.0049` n `198`; fx avg `0.0011` n `6`; index avg `-0.0059` n `27`; metal avg `0.0047` n `21`; unknown avg `0.448` n `1356`
- 4h: commodity avg `-0.0633` n `13`; crypto_alt avg `0.7789` n `240`; crypto_major avg `0.2749` n `8`; equity avg `0.0167` n `198`; fx avg `0.0226` n `6`; index avg `-0.0008` n `27`; metal avg `-0.0443` n `21`; unknown avg `133.5673` n `1284`
- 24h: commodity avg `0.0746` n `13`; crypto_alt avg `0.7822` n `240`; crypto_major avg `0.648` n `8`; equity avg `-0.4103` n `198`; fx avg `0.0017` n `6`; index avg `-0.0535` n `27`; metal avg `0.0454` n `21`; unknown avg `162.0553` n `1076`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1147`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0896`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0712`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0704`, n `668`, weak_sample_signal
