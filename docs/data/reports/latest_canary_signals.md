# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T18:52:36.314061+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0765` n `13`; crypto_alt avg `-0.4217` n `240`; crypto_major avg `-0.5158` n `8`; equity avg `-0.1616` n `169`; fx avg `0.0041` n `6`; index avg `-0.023` n `27`; metal avg `-0.0242` n `21`; unknown avg `0.0993` n `1272`
- 1h: commodity avg `-0.0088` n `13`; crypto_alt avg `0.5014` n `240`; crypto_major avg `0.3024` n `8`; equity avg `0.3367` n `169`; fx avg `0.0083` n `6`; index avg `0.0303` n `27`; metal avg `0.0677` n `21`; unknown avg `2.7646` n `1256`
- 4h: commodity avg `-0.418` n `13`; crypto_alt avg `0.8562` n `240`; crypto_major avg `0.6935` n `8`; equity avg `0.2554` n `169`; fx avg `0.0382` n `6`; index avg `0.0205` n `27`; metal avg `-0.16` n `21`; unknown avg `588.3855` n `1248`
- 24h: commodity avg `-0.6992` n `13`; crypto_alt avg `0.7869` n `240`; crypto_major avg `-0.2738` n `8`; equity avg `-3.7739` n `169`; fx avg `-0.0581` n `6`; index avg `-0.3224` n `27`; metal avg `-0.4516` n `21`; unknown avg `444.1689` n `1033`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1405`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.119`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1168`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1116`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0879`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
