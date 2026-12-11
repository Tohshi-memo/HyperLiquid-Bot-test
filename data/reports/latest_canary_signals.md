# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T04:52:40.082250+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0018` n `13`; crypto_alt avg `-0.2326` n `240`; crypto_major avg `-0.421` n `8`; equity avg `-0.3199` n `169`; fx avg `-0.0046` n `6`; index avg `-0.0421` n `27`; metal avg `-0.0163` n `21`; unknown avg `-0.1698` n `1272`
- 1h: commodity avg `-0.0579` n `13`; crypto_alt avg `0.4706` n `240`; crypto_major avg `0.3259` n `8`; equity avg `-0.1196` n `169`; fx avg `-0.0101` n `6`; index avg `-0.0224` n `27`; metal avg `0.0304` n `21`; unknown avg `2.5078` n `1240`
- 4h: commodity avg `-0.2101` n `13`; crypto_alt avg `-0.2091` n `240`; crypto_major avg `-0.6386` n `8`; equity avg `-0.4556` n `169`; fx avg `0.0034` n `6`; index avg `-0.1443` n `27`; metal avg `-0.2947` n `21`; unknown avg `1.1196` n `1232`
- 24h: commodity avg `-0.1795` n `13`; crypto_alt avg `-2.403` n `240`; crypto_major avg `-3.3589` n `8`; equity avg `-4.5599` n `169`; fx avg `-0.1316` n `6`; index avg `-0.6061` n `27`; metal avg `-1.4053` n `21`; unknown avg `586.1305` n `996`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1881`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1596`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1378`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1318`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1199`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1071`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.103`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0759`, n `668`, weak_sample_signal
