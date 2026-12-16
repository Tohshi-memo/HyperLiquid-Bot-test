# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T02:52:29.120525+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0822` n `13`; crypto_alt avg `0.1971` n `240`; crypto_major avg `0.2619` n `8`; equity avg `0.3591` n `169`; fx avg `-0.0339` n `6`; index avg `0.0336` n `27`; metal avg `0.0106` n `21`; unknown avg `-0.1027` n `1280`
- 1h: commodity avg `0.0867` n `13`; crypto_alt avg `0.9774` n `240`; crypto_major avg `0.659` n `8`; equity avg `1.1006` n `169`; fx avg `-0.0379` n `6`; index avg `0.167` n `27`; metal avg `0.0612` n `21`; unknown avg `0.7597` n `1262`
- 4h: commodity avg `0.2442` n `13`; crypto_alt avg `0.5681` n `240`; crypto_major avg `-0.37` n `8`; equity avg `0.1787` n `169`; fx avg `0.1134` n `6`; index avg `0.0745` n `27`; metal avg `-0.1489` n `21`; unknown avg `2.6032` n `1240`
- 24h: commodity avg `0.0999` n `13`; crypto_alt avg `1.3151` n `240`; crypto_major avg `-0.0538` n `8`; equity avg `-0.5218` n `169`; fx avg `0.2517` n `6`; index avg `-0.0891` n `27`; metal avg `-0.0072` n `21`; unknown avg `45.0876` n `1125`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.164`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1625`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1617`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1611`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1338`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1271`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1238`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1185`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1067`, n `668`, weak_sample_signal
