# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T23:37:27.796035+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0066` n `13`; crypto_alt avg `-0.0455` n `240`; crypto_major avg `0.0792` n `8`; equity avg `0.0063` n `169`; fx avg `0.0182` n `6`; index avg `0.0034` n `27`; metal avg `0.0436` n `21`; unknown avg `18.805` n `1271`
- 1h: commodity avg `-0.1711` n `13`; crypto_alt avg `0.1856` n `240`; crypto_major avg `0.293` n `8`; equity avg `0.081` n `169`; fx avg `0.012` n `6`; index avg `0.0138` n `27`; metal avg `0.1711` n `21`; unknown avg `20.4977` n `1243`
- 4h: commodity avg `-0.1682` n `13`; crypto_alt avg `-0.1313` n `240`; crypto_major avg `-0.2209` n `8`; equity avg `-0.4628` n `169`; fx avg `-0.0613` n `6`; index avg `-0.0388` n `27`; metal avg `0.1327` n `21`; unknown avg `83.7053` n `1183`
- 24h: commodity avg `-0.0807` n `13`; crypto_alt avg `4.7637` n `240`; crypto_major avg `7.0173` n `8`; equity avg `1.7604` n `169`; fx avg `-0.0369` n `6`; index avg `0.1628` n `27`; metal avg `0.3385` n `21`; unknown avg `65.2607` n `1037`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1771`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1521`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1441`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1226`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1051`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0952`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
