# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T23:52:25.262291+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0048` n `13`; crypto_alt avg `0.1501` n `240`; crypto_major avg `0.0951` n `8`; equity avg `-0.1184` n `169`; fx avg `0.0` n `6`; index avg `-0.0173` n `27`; metal avg `-0.003` n `21`; unknown avg `0.139` n `1277`
- 1h: commodity avg `0.0176` n `13`; crypto_alt avg `0.1623` n `240`; crypto_major avg `0.0675` n `8`; equity avg `-0.0832` n `169`; fx avg `-0.032` n `6`; index avg `-0.0185` n `27`; metal avg `-0.0061` n `21`; unknown avg `-0.0463` n `1257`
- 4h: commodity avg `-0.1273` n `13`; crypto_alt avg `0.5366` n `240`; crypto_major avg `0.7874` n `8`; equity avg `0.0694` n `169`; fx avg `-0.0472` n `6`; index avg `-0.0211` n `27`; metal avg `0.0718` n `21`; unknown avg `0.3025` n `1167`
- 24h: commodity avg `-1.3217` n `13`; crypto_alt avg `1.0339` n `240`; crypto_major avg `-0.1388` n `8`; equity avg `1.5445` n `169`; fx avg `-0.0779` n `6`; index avg `0.1449` n `27`; metal avg `0.412` n `21`; unknown avg `214.0822` n `956`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1749`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1193`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1138`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1078`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.103`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
