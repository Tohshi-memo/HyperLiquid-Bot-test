# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T10:37:33.891585+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.74` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0119` n `13`; crypto_alt avg `-0.2795` n `240`; crypto_major avg `-0.2985` n `8`; equity avg `-0.1317` n `206`; fx avg `-0.0157` n `6`; index avg `-0.0308` n `27`; metal avg `-0.046` n `21`; unknown avg `0.139` n `1374`
- 1h: commodity avg `-0.0106` n `13`; crypto_alt avg `-0.1335` n `240`; crypto_major avg `-0.2369` n `8`; equity avg `0.0679` n `206`; fx avg `-0.0137` n `6`; index avg `-0.0311` n `27`; metal avg `-0.0283` n `21`; unknown avg `6.413` n `1350`
- 4h: commodity avg `0.0604` n `13`; crypto_alt avg `-0.8115` n `240`; crypto_major avg `-0.8427` n `8`; equity avg `-0.6175` n `206`; fx avg `0.0606` n `6`; index avg `-0.0494` n `27`; metal avg `-0.1603` n `21`; unknown avg `3.8305` n `1210`
- 24h: commodity avg `-0.3115` n `13`; crypto_alt avg `-3.7808` n `240`; crypto_major avg `-3.0059` n `8`; equity avg `-2.3466` n `206`; fx avg `0.1177` n `6`; index avg `-0.1786` n `27`; metal avg `-0.4136` n `21`; unknown avg `3.8237` n `1053`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1262`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1068`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1029`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1022`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.101`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0998`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0779`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
