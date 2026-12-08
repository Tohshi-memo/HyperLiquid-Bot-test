# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T09:22:26.709724+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0064` n `13`; crypto_alt avg `0.1522` n `240`; crypto_major avg `0.1881` n `8`; equity avg `-0.1003` n `169`; fx avg `0.0061` n `6`; index avg `-0.0147` n `27`; metal avg `0.0077` n `21`; unknown avg `7.8859` n `1272`
- 1h: commodity avg `-0.0944` n `13`; crypto_alt avg `0.742` n `240`; crypto_major avg `0.6761` n `8`; equity avg `0.2398` n `169`; fx avg `-0.056` n `6`; index avg `0.0325` n `27`; metal avg `0.0278` n `21`; unknown avg `0.3417` n `1256`
- 4h: commodity avg `0.2747` n `13`; crypto_alt avg `1.0219` n `240`; crypto_major avg `0.4315` n `8`; equity avg `0.2563` n `169`; fx avg `0.0177` n `6`; index avg `0.0447` n `27`; metal avg `0.0244` n `21`; unknown avg `42.9604` n `1186`
- 24h: commodity avg `-0.72` n `13`; crypto_alt avg `0.5783` n `240`; crypto_major avg `-2.7631` n `8`; equity avg `2.4474` n `169`; fx avg `0.0802` n `6`; index avg `-0.0042` n `27`; metal avg `-0.3177` n `21`; unknown avg `11.1509` n `1132`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1178`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1178`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1142`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1058`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1054`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1018`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0998`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0992`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.099`, n `668`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
