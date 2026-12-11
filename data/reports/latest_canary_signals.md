# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T11:07:30.237137+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0462` n `13`; crypto_alt avg `-0.1393` n `240`; crypto_major avg `-0.2924` n `8`; equity avg `-0.0994` n `169`; fx avg `0.0033` n `6`; index avg `-0.0061` n `27`; metal avg `0.0205` n `21`; unknown avg `-0.1847` n `1259`
- 1h: commodity avg `-0.2214` n `13`; crypto_alt avg `0.3681` n `240`; crypto_major avg `-0.1581` n `8`; equity avg `0.7324` n `169`; fx avg `-0.0236` n `6`; index avg `0.1024` n `27`; metal avg `0.0737` n `21`; unknown avg `0.1733` n `1261`
- 4h: commodity avg `-0.2713` n `13`; crypto_alt avg `0.9674` n `240`; crypto_major avg `0.167` n `8`; equity avg `1.5741` n `169`; fx avg `0.0686` n `6`; index avg `0.1773` n `27`; metal avg `0.5763` n `21`; unknown avg `63.104` n `1066`
- 24h: commodity avg `-0.5251` n `13`; crypto_alt avg `-1.2239` n `240`; crypto_major avg `-2.0361` n `8`; equity avg `-2.5761` n `169`; fx avg `-0.1147` n `6`; index avg `-0.4125` n `27`; metal avg `-0.5034` n `21`; unknown avg `-0.3447` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1528`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1411`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.121`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1049`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0934`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
