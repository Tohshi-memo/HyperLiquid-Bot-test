# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T13:37:25.247711+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0064` n `13`; crypto_alt avg `0.077` n `240`; crypto_major avg `-0.219` n `8`; equity avg `-0.0455` n `169`; fx avg `0.0145` n `6`; index avg `-0.0006` n `27`; metal avg `-0.0423` n `21`; unknown avg `-0.2296` n `1281`
- 1h: commodity avg `0.3942` n `13`; crypto_alt avg `-0.0545` n `240`; crypto_major avg `-0.6695` n `8`; equity avg `0.1173` n `169`; fx avg `0.0247` n `6`; index avg `-0.0129` n `27`; metal avg `-0.2081` n `21`; unknown avg `0.0377` n `1263`
- 4h: commodity avg `0.6123` n `13`; crypto_alt avg `0.2523` n `240`; crypto_major avg `-0.3224` n `8`; equity avg `0.4786` n `169`; fx avg `-0.0902` n `6`; index avg `0.0168` n `27`; metal avg `-0.0973` n `21`; unknown avg `3.8671` n `1252`
- 24h: commodity avg `0.4659` n `13`; crypto_alt avg `-0.4494` n `240`; crypto_major avg `-2.1147` n `8`; equity avg `1.0715` n `169`; fx avg `0.0159` n `6`; index avg `-0.014` n `27`; metal avg `-0.4081` n `21`; unknown avg `43.9219` n `1148`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1559`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1483`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1313`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1283`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0667`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0535`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0505`, n `668`, weak_sample_signal
