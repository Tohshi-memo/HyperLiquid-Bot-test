# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T11:52:31.915771+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0319` n `13`; crypto_alt avg `0.0282` n `240`; crypto_major avg `0.063` n `8`; equity avg `0.0038` n `198`; fx avg `0.0047` n `6`; index avg `0.0006` n `27`; metal avg `0.0054` n `21`; unknown avg `0.0386` n `1368`
- 1h: commodity avg `0.0131` n `13`; crypto_alt avg `-0.3293` n `240`; crypto_major avg `-0.3212` n `8`; equity avg `0.0278` n `198`; fx avg `-0.0049` n `6`; index avg `0.0128` n `27`; metal avg `0.0075` n `21`; unknown avg `-0.2966` n `1350`
- 4h: commodity avg `-0.0336` n `13`; crypto_alt avg `0.2922` n `240`; crypto_major avg `0.6493` n `8`; equity avg `0.0579` n `198`; fx avg `-0.0074` n `6`; index avg `0.0153` n `27`; metal avg `0.0117` n `21`; unknown avg `-0.2399` n `1296`
- 24h: commodity avg `-0.4005` n `13`; crypto_alt avg `1.5446` n `240`; crypto_major avg `2.4701` n `8`; equity avg `-0.0052` n `198`; fx avg `0.0158` n `6`; index avg `-0.0342` n `27`; metal avg `0.0099` n `21`; unknown avg `0.8634` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1288`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.091`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0762`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0701`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0654`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0652`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0612`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0605`, n `668`, weak_sample_signal
