# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T16:52:26.369062+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0126` n `13`; crypto_alt avg `-0.1108` n `240`; crypto_major avg `-0.0959` n `8`; equity avg `-0.0184` n `169`; fx avg `0.0075` n `6`; index avg `-0.0665` n `27`; metal avg `0.0019` n `21`; unknown avg `-0.221` n `1277`
- 1h: commodity avg `0.0118` n `13`; crypto_alt avg `-0.3778` n `240`; crypto_major avg `-0.4351` n `8`; equity avg `-0.1219` n `169`; fx avg `-0.0079` n `6`; index avg `-0.0269` n `27`; metal avg `-0.01` n `21`; unknown avg `2.8993` n `1243`
- 4h: commodity avg `0.035` n `13`; crypto_alt avg `-0.3654` n `240`; crypto_major avg `-0.2206` n `8`; equity avg `-0.146` n `169`; fx avg `-0.0235` n `6`; index avg `-0.0397` n `27`; metal avg `-0.0159` n `21`; unknown avg `-0.2437` n `1237`
- 24h: commodity avg `0.3048` n `13`; crypto_alt avg `-0.3254` n `240`; crypto_major avg `-0.1233` n `8`; equity avg `0.0007` n `169`; fx avg `0.0025` n `6`; index avg `-0.0179` n `27`; metal avg `0.0186` n `21`; unknown avg `2.4268` n `1088`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1498`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1475`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1351`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1137`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0978`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
