# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T23:07:40.025453+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.012` n `13`; crypto_alt avg `-0.2421` n `240`; crypto_major avg `-0.335` n `8`; equity avg `0.2363` n `188`; fx avg `-0.0016` n `6`; index avg `0.0442` n `27`; metal avg `0.0011` n `21`; unknown avg `0.2177` n `1272`
- 1h: commodity avg `-0.0057` n `13`; crypto_alt avg `0.0195` n `240`; crypto_major avg `-0.0923` n `8`; equity avg `0.2386` n `188`; fx avg `-0.007` n `6`; index avg `0.0333` n `27`; metal avg `0.0147` n `21`; unknown avg `2.3276` n `1278`
- 4h: commodity avg `0.0946` n `13`; crypto_alt avg `0.0241` n `240`; crypto_major avg `0.3284` n `8`; equity avg `0.3912` n `188`; fx avg `-0.0078` n `6`; index avg `0.0739` n `27`; metal avg `0.0264` n `21`; unknown avg `0.7335` n `1092`
- 24h: commodity avg `0.3802` n `13`; crypto_alt avg `-2.4703` n `240`; crypto_major avg `-2.198` n `8`; equity avg `0.2548` n `187`; fx avg `-0.0813` n `6`; index avg `0.0498` n `27`; metal avg `-0.3349` n `21`; unknown avg `0.502` n `832`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1185`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0895`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0631`, n `668`, weak_sample_signal
