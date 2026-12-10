# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T11:37:32.534433+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0767` n `13`; crypto_alt avg `-0.1995` n `240`; crypto_major avg `-0.0977` n `8`; equity avg `-0.2549` n `169`; fx avg `-0.0075` n `6`; index avg `-0.033` n `27`; metal avg `-0.0555` n `21`; unknown avg `-0.0141` n `1274`
- 1h: commodity avg `0.003` n `13`; crypto_alt avg `0.254` n `240`; crypto_major avg `0.4955` n `8`; equity avg `0.4646` n `169`; fx avg `-0.0097` n `6`; index avg `0.0418` n `27`; metal avg `0.1484` n `21`; unknown avg `1.0147` n `1260`
- 4h: commodity avg `0.1083` n `13`; crypto_alt avg `-0.9771` n `240`; crypto_major avg `-0.7378` n `8`; equity avg `0.2256` n `169`; fx avg `0.0144` n `6`; index avg `0.0172` n `27`; metal avg `0.098` n `21`; unknown avg `66.9614` n `1218`
- 24h: commodity avg `-0.0954` n `13`; crypto_alt avg `1.0463` n `240`; crypto_major avg `0.173` n `8`; equity avg `2.4625` n `169`; fx avg `0.0011` n `6`; index avg `0.1443` n `27`; metal avg `0.0881` n `21`; unknown avg `81.503` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.144`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.104`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.094`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.064`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0585`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0522`, n `668`, weak_sample_signal
