# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T22:37:25.267743+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0249` n `13`; crypto_alt avg `0.1129` n `240`; crypto_major avg `0.3085` n `8`; equity avg `0.0498` n `169`; fx avg `0.011` n `6`; index avg `-0.0009` n `27`; metal avg `0.0075` n `21`; unknown avg `0.1476` n `1273`
- 1h: commodity avg `-0.0878` n `13`; crypto_alt avg `-0.3106` n `240`; crypto_major avg `-0.2554` n `8`; equity avg `-0.0948` n `169`; fx avg `0.0139` n `6`; index avg `-0.0021` n `27`; metal avg `0.0031` n `21`; unknown avg `0.2144` n `1239`
- 4h: commodity avg `-0.0076` n `13`; crypto_alt avg `-0.5965` n `240`; crypto_major avg `-0.329` n `8`; equity avg `-0.0881` n `169`; fx avg `0.0343` n `6`; index avg `-0.001` n `27`; metal avg `-0.0139` n `21`; unknown avg `0.2058` n `1191`
- 24h: commodity avg `-0.0276` n `13`; crypto_alt avg `-0.1949` n `240`; crypto_major avg `0.3317` n `8`; equity avg `0.0698` n `169`; fx avg `0.0349` n `6`; index avg `0.0155` n `27`; metal avg `-0.0046` n `21`; unknown avg `1.0157` n `1064`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.149`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1447`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1349`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1032`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.1013`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0994`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
