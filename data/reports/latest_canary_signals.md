# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T14:37:37.063816+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1261` n `13`; crypto_alt avg `0.0502` n `240`; crypto_major avg `0.0616` n `8`; equity avg `1.4554` n `169`; fx avg `-0.033` n `6`; index avg `0.0957` n `27`; metal avg `-0.1283` n `21`; unknown avg `0.4381` n `1279`
- 1h: commodity avg `0.1116` n `13`; crypto_alt avg `-0.1397` n `240`; crypto_major avg `-0.0076` n `8`; equity avg `1.4315` n `169`; fx avg `-0.0167` n `6`; index avg `0.107` n `27`; metal avg `-0.2185` n `21`; unknown avg `0.4195` n `1263`
- 4h: commodity avg `-0.1689` n `13`; crypto_alt avg `0.0151` n `240`; crypto_major avg `0.3347` n `8`; equity avg `1.6593` n `169`; fx avg `-0.0897` n `6`; index avg `0.1449` n `27`; metal avg `0.1474` n `21`; unknown avg `0.4469` n `1251`
- 24h: commodity avg `0.0392` n `13`; crypto_alt avg `-0.4903` n `240`; crypto_major avg `-0.6252` n `8`; equity avg `0.3593` n `169`; fx avg `-0.0592` n `6`; index avg `0.048` n `27`; metal avg `-0.5529` n `21`; unknown avg `1.3869` n `1019`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1596`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1158`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1102`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.109`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0981`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0791`, n `668`, weak_sample_signal
