# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T08:52:27.615482+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0075` n `13`; crypto_alt avg `0.0506` n `240`; crypto_major avg `0.1159` n `8`; equity avg `0.0328` n `169`; fx avg `-0.0015` n `6`; index avg `0.0068` n `27`; metal avg `0.0035` n `21`; unknown avg `0.8231` n `1275`
- 1h: commodity avg `-0.0755` n `13`; crypto_alt avg `0.0106` n `240`; crypto_major avg `0.0379` n `8`; equity avg `-0.0227` n `169`; fx avg `0.001` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0226` n `21`; unknown avg `0.1954` n `1221`
- 4h: commodity avg `-0.1084` n `13`; crypto_alt avg `-0.5671` n `240`; crypto_major avg `-0.2016` n `8`; equity avg `-0.0881` n `169`; fx avg `-0.0101` n `6`; index avg `-0.0027` n `27`; metal avg `-0.0196` n `21`; unknown avg `0.1381` n `1197`
- 24h: commodity avg `-0.8817` n `13`; crypto_alt avg `1.1576` n `240`; crypto_major avg `1.4168` n `8`; equity avg `2.19` n `169`; fx avg `-0.1078` n `6`; index avg `0.3028` n `27`; metal avg `0.1991` n `21`; unknown avg `2.5198` n `1098`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.17`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1145`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1143`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1086`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1048`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1004`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0964`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
