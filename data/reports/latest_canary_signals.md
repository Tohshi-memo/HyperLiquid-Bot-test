# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T12:37:27.569325+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0028` n `13`; crypto_alt avg `0.2842` n `240`; crypto_major avg `0.2303` n `8`; equity avg `0.3159` n `169`; fx avg `0.0175` n `6`; index avg `0.0376` n `27`; metal avg `0.0523` n `21`; unknown avg `0.0659` n `1281`
- 1h: commodity avg `0.0411` n `13`; crypto_alt avg `0.1424` n `240`; crypto_major avg `-0.0111` n `8`; equity avg `0.4091` n `169`; fx avg `-0.041` n `6`; index avg `0.0398` n `27`; metal avg `0.0203` n `21`; unknown avg `-0.0212` n `1254`
- 4h: commodity avg `0.1068` n `13`; crypto_alt avg `-0.2713` n `240`; crypto_major avg `-0.5861` n `8`; equity avg `0.4838` n `169`; fx avg `-0.0604` n `6`; index avg `0.0587` n `27`; metal avg `-0.0212` n `21`; unknown avg `-0.4058` n `1252`
- 24h: commodity avg `0.1622` n `13`; crypto_alt avg `-0.8743` n `240`; crypto_major avg `-1.4837` n `8`; equity avg `0.6448` n `169`; fx avg `-0.0049` n `6`; index avg `-0.043` n `27`; metal avg `-0.3198` n `21`; unknown avg `43.5254` n `1148`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1634`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1606`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1463`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1401`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1141`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1026`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.058`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0564`, n `668`, weak_sample_signal
