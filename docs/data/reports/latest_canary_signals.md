# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T21:52:30.253755+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0371` n `13`; crypto_alt avg `-0.2611` n `240`; crypto_major avg `-0.0713` n `8`; equity avg `-0.182` n `169`; fx avg `-0.004` n `6`; index avg `-0.0065` n `27`; metal avg `0.0049` n `21`; unknown avg `1.0632` n `1277`
- 1h: commodity avg `-0.0659` n `13`; crypto_alt avg `-0.1695` n `240`; crypto_major avg `-0.2749` n `8`; equity avg `-0.1542` n `169`; fx avg `-0.0077` n `6`; index avg `0.0102` n `27`; metal avg `-0.0354` n `21`; unknown avg `4.2635` n `1225`
- 4h: commodity avg `-0.1159` n `13`; crypto_alt avg `-0.9966` n `240`; crypto_major avg `-0.721` n `8`; equity avg `-0.3913` n `169`; fx avg `0.0042` n `6`; index avg `-0.0272` n `27`; metal avg `-0.0751` n `21`; unknown avg `2.32` n `1203`
- 24h: commodity avg `-0.1744` n `13`; crypto_alt avg `-2.2328` n `240`; crypto_major avg `-2.2221` n `8`; equity avg `-1.9997` n `169`; fx avg `-0.1343` n `6`; index avg `-0.1683` n `27`; metal avg `-0.9027` n `21`; unknown avg `0.2994` n `985`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1736`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1424`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1243`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1184`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1168`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1157`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0965`, n `668`, weak_sample_signal
