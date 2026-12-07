# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T02:07:25.903527+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0421` n `13`; crypto_alt avg `0.7689` n `240`; crypto_major avg `0.8079` n `8`; equity avg `0.3209` n `169`; fx avg `-0.0087` n `6`; index avg `0.0476` n `27`; metal avg `0.1051` n `21`; unknown avg `0.4901` n `1252`
- 1h: commodity avg `0.229` n `13`; crypto_alt avg `1.1012` n `240`; crypto_major avg `1.1328` n `8`; equity avg `1.2831` n `169`; fx avg `-0.044` n `6`; index avg `0.1694` n `27`; metal avg `-0.0256` n `21`; unknown avg `0.4721` n `1247`
- 4h: commodity avg `0.08` n `13`; crypto_alt avg `0.5644` n `240`; crypto_major avg `0.1868` n `8`; equity avg `-0.8028` n `169`; fx avg `-0.0517` n `6`; index avg `-0.1004` n `27`; metal avg `-0.0528` n `21`; unknown avg `298.9903` n `1207`
- 24h: commodity avg `0.1443` n `13`; crypto_alt avg `4.2472` n `240`; crypto_major avg `4.9639` n `8`; equity avg `0.6327` n `169`; fx avg `-0.0812` n `6`; index avg `0.0923` n `27`; metal avg `0.0918` n `21`; unknown avg `60.1215` n `1025`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1683`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1356`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1293`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0987`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0964`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
