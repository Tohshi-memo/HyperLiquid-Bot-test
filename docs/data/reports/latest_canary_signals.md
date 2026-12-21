# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T06:52:24.998155+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0817` n `13`; crypto_alt avg `-0.2588` n `240`; crypto_major avg `-0.2571` n `8`; equity avg `-0.0291` n `170`; fx avg `-0.0007` n `6`; index avg `0.001` n `27`; metal avg `-0.0077` n `21`; unknown avg `0.3643` n `1283`
- 1h: commodity avg `-0.1323` n `13`; crypto_alt avg `-0.2342` n `240`; crypto_major avg `0.0453` n `8`; equity avg `0.007` n `170`; fx avg `0.0026` n `6`; index avg `-0.0038` n `27`; metal avg `-0.0672` n `21`; unknown avg `-0.1765` n `1239`
- 4h: commodity avg `-0.2374` n `13`; crypto_alt avg `0.0936` n `240`; crypto_major avg `0.327` n `8`; equity avg `0.9066` n `170`; fx avg `-0.0612` n `6`; index avg `0.0699` n `27`; metal avg `-0.0044` n `21`; unknown avg `-0.1295` n `1215`
- 24h: commodity avg `-0.0999` n `13`; crypto_alt avg `-2.0686` n `240`; crypto_major avg `-1.0356` n `8`; equity avg `0.9486` n `170`; fx avg `-0.1137` n `6`; index avg `0.0913` n `27`; metal avg `0.071` n `21`; unknown avg `1.0731` n `974`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1147`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0727`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0697`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0632`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0584`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0563`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0554`, n `668`, weak_sample_signal
