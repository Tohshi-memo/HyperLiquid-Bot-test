# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T22:07:32.393153+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0005` n `13`; crypto_alt avg `0.0117` n `240`; crypto_major avg `0.2663` n `8`; equity avg `-0.0352` n `188`; fx avg `-0.0021` n `6`; index avg `0.003` n `27`; metal avg `0.0015` n `21`; unknown avg `-0.2644` n `1272`
- 1h: commodity avg `-0.0002` n `13`; crypto_alt avg `0.0248` n `240`; crypto_major avg `0.4789` n `8`; equity avg `-0.1015` n `188`; fx avg `0.0004` n `6`; index avg `0.0004` n `27`; metal avg `0.0195` n `21`; unknown avg `247.243` n `1268`
- 4h: commodity avg `0.1509` n `13`; crypto_alt avg `0.1741` n `240`; crypto_major avg `0.3444` n `8`; equity avg `0.0928` n `188`; fx avg `0.0071` n `6`; index avg `0.0545` n `27`; metal avg `0.0408` n `21`; unknown avg `-0.1573` n `1096`
- 24h: commodity avg `0.3218` n `13`; crypto_alt avg `-2.8548` n `240`; crypto_major avg `-2.4783` n `8`; equity avg `0.1666` n `187`; fx avg `-0.0841` n `6`; index avg `0.0426` n `27`; metal avg `-0.2036` n `21`; unknown avg `-0.1879` n `840`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1243`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0759`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0716`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
