# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T07:37:26.444393+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.01` n `13`; crypto_alt avg `0.1331` n `240`; crypto_major avg `0.0756` n `8`; equity avg `0.0564` n `169`; fx avg `-0.0211` n `6`; index avg `0.0277` n `27`; metal avg `0.0839` n `21`; unknown avg `-0.0069` n `1280`
- 1h: commodity avg `0.0432` n `13`; crypto_alt avg `-0.1022` n `240`; crypto_major avg `-0.0756` n `8`; equity avg `-0.0029` n `169`; fx avg `-0.0439` n `6`; index avg `0.0026` n `27`; metal avg `0.1102` n `21`; unknown avg `0.0479` n `1256`
- 4h: commodity avg `-0.0099` n `13`; crypto_alt avg `-0.9798` n `240`; crypto_major avg `-0.7493` n `8`; equity avg `0.0991` n `169`; fx avg `-0.0644` n `6`; index avg `-0.0595` n `27`; metal avg `0.0405` n `21`; unknown avg `0.5944` n `1222`
- 24h: commodity avg `-0.0641` n `13`; crypto_alt avg `1.5903` n `240`; crypto_major avg `1.3344` n `8`; equity avg `0.2176` n `169`; fx avg `0.0937` n `6`; index avg `-0.1146` n `27`; metal avg `-0.1021` n `21`; unknown avg `45.4215` n `1118`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1657`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1543`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1523`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1301`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1256`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1243`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1191`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
