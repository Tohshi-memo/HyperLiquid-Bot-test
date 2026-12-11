# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T07:22:26.681005+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0383` n `13`; crypto_alt avg `-0.0107` n `240`; crypto_major avg `0.0217` n `8`; equity avg `-0.0691` n `169`; fx avg `0.012` n `6`; index avg `-0.0121` n `27`; metal avg `0.0477` n `21`; unknown avg `-0.0906` n `1254`
- 1h: commodity avg `-0.0894` n `13`; crypto_alt avg `0.0113` n `240`; crypto_major avg `0.2705` n `8`; equity avg `0.1959` n `169`; fx avg `0.0176` n `6`; index avg `-0.0016` n `27`; metal avg `0.1619` n `21`; unknown avg `-0.0189` n `1236`
- 4h: commodity avg `-0.3818` n `13`; crypto_alt avg `-0.0688` n `240`; crypto_major avg `0.0622` n `8`; equity avg `0.1808` n `169`; fx avg `-0.0403` n `6`; index avg `-0.0562` n `27`; metal avg `0.2388` n `21`; unknown avg `-0.3291` n `1192`
- 24h: commodity avg `-0.3192` n `13`; crypto_alt avg `-3.2093` n `240`; crypto_major avg `-3.3015` n `8`; equity avg `-4.1987` n `169`; fx avg `-0.1429` n `6`; index avg `-0.6079` n `27`; metal avg `-1.0489` n `21`; unknown avg `78.8403` n `1052`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1761`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1616`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1397`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.136`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1223`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1218`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
