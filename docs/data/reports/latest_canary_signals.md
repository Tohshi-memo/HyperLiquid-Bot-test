# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T10:51:22.330442+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0615` n `13`; crypto_alt avg `-0.1024` n `240`; crypto_major avg `-0.1035` n `8`; equity avg `-0.1208` n `169`; fx avg `-0.0036` n `6`; index avg `-0.0101` n `27`; metal avg `-0.0629` n `21`; unknown avg `1.1727` n `1272`
- 1h: commodity avg `0.1329` n `13`; crypto_alt avg `-0.1982` n `240`; crypto_major avg `-0.2332` n `8`; equity avg `-0.3192` n `169`; fx avg `0.0224` n `6`; index avg `-0.0443` n `27`; metal avg `-0.1092` n `21`; unknown avg `1.437` n `1256`
- 4h: commodity avg `0.4025` n `13`; crypto_alt avg `0.2071` n `240`; crypto_major avg `-0.3351` n `8`; equity avg `-0.6684` n `169`; fx avg `-0.003` n `6`; index avg `-0.0528` n `27`; metal avg `-0.1896` n `21`; unknown avg `42.4033` n `1202`
- 24h: commodity avg `-0.5007` n `13`; crypto_alt avg `1.1788` n `240`; crypto_major avg `-2.1673` n `8`; equity avg `2.7799` n `169`; fx avg `0.106` n `6`; index avg `-0.0038` n `27`; metal avg `-0.2068` n `21`; unknown avg `11.7145` n `1132`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1132`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1066`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1066`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1036`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1027`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1005`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
