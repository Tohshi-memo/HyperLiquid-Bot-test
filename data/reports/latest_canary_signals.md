# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T06:22:23.117419+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.028` n `13`; crypto_alt avg `0.1059` n `240`; crypto_major avg `0.0507` n `8`; equity avg `0.0358` n `169`; fx avg `0.011` n `6`; index avg `0.0127` n `27`; metal avg `-0.0035` n `21`; unknown avg `2.0783` n `1270`
- 1h: commodity avg `0.0233` n `13`; crypto_alt avg `0.6202` n `240`; crypto_major avg `0.3285` n `8`; equity avg `0.2617` n `169`; fx avg `0.0448` n `6`; index avg `0.0428` n `27`; metal avg `0.0892` n `21`; unknown avg `2.6265` n `1242`
- 4h: commodity avg `0.0636` n `13`; crypto_alt avg `1.2275` n `240`; crypto_major avg `1.0321` n `8`; equity avg `1.0953` n `169`; fx avg `0.0962` n `6`; index avg `0.1482` n `27`; metal avg `-0.0088` n `21`; unknown avg `0.9289` n `1220`
- 24h: commodity avg `-1.118` n `13`; crypto_alt avg `1.0129` n `240`; crypto_major avg `-1.8503` n `8`; equity avg `3.432` n `169`; fx avg `0.1115` n `6`; index avg `0.1106` n `27`; metal avg `-0.0947` n `21`; unknown avg `174.1567` n `1000`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.123`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1187`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.11`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1062`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0985`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0872`, n `668`, weak_sample_signal
