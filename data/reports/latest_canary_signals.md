# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T19:37:27.930183+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2617` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.1543` n `13`; crypto_alt avg `0.0534` n `240`; crypto_major avg `-0.07` n `8`; equity avg `-0.315` n `169`; fx avg `-0.0085` n `6`; index avg `-0.0242` n `27`; metal avg `0.0068` n `21`; unknown avg `-0.0476` n `1262`
- 1h: commodity avg `-0.238` n `13`; crypto_alt avg `-0.4103` n `240`; crypto_major avg `-0.7844` n `8`; equity avg `-0.4875` n `169`; fx avg `-0.0035` n `6`; index avg `-0.0446` n `27`; metal avg `0.0012` n `21`; unknown avg `3.6795` n `1248`
- 4h: commodity avg `-0.5464` n `13`; crypto_alt avg `-0.5673` n `240`; crypto_major avg `-1.3355` n `8`; equity avg `-1.0093` n `169`; fx avg `-0.0126` n `6`; index avg `-0.0738` n `27`; metal avg `-0.0512` n `21`; unknown avg `0.849` n `1236`
- 24h: commodity avg `-0.8496` n `13`; crypto_alt avg `0.8361` n `240`; crypto_major avg `-0.528` n `8`; equity avg `-4.0236` n `169`; fx avg `-0.0837` n `6`; index avg `-0.3317` n `27`; metal avg `-0.4447` n `21`; unknown avg `158.2849` n `1021`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1522`, n `669`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1201`, n `669`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1113`, n `669`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1096`, n `669`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0994`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0988`, n `669`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0956`, n `669`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.088`, n `669`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0846`, n `669`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.083`, n `669`, weak_sample_signal
