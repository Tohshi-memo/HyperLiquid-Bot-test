# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T07:22:29.433325+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.096` n `13`; crypto_alt avg `-0.1856` n `240`; crypto_major avg `-0.4909` n `8`; equity avg `-0.1394` n `169`; fx avg `-0.0143` n `6`; index avg `-0.0223` n `27`; metal avg `-0.0359` n `21`; unknown avg `-0.135` n `1246`
- 1h: commodity avg `-0.1538` n `13`; crypto_alt avg `0.0794` n `240`; crypto_major avg `-0.2381` n `8`; equity avg `0.1793` n `169`; fx avg `-0.0258` n `6`; index avg `0.0052` n `27`; metal avg `0.0099` n `21`; unknown avg `0.1178` n `1182`
- 4h: commodity avg `-0.1124` n `13`; crypto_alt avg `0.6264` n `240`; crypto_major avg `-0.283` n `8`; equity avg `0.0052` n `169`; fx avg `-0.0165` n `6`; index avg `-0.0045` n `27`; metal avg `-0.063` n `21`; unknown avg `-0.242` n `1156`
- 24h: commodity avg `-0.4837` n `13`; crypto_alt avg `1.4452` n `240`; crypto_major avg `1.1925` n `8`; equity avg `2.2002` n `169`; fx avg `0.0198` n `6`; index avg `0.1247` n `27`; metal avg `0.0576` n `21`; unknown avg `0.6687` n `994`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1386`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1163`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1058`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0957`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0584`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0583`, n `668`, weak_sample_signal
