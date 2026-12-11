# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T05:22:34.944699+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0028` n `13`; crypto_alt avg `-0.2204` n `240`; crypto_major avg `-0.2053` n `8`; equity avg `-0.0017` n `169`; fx avg `-0.011` n `6`; index avg `0.0052` n `27`; metal avg `-0.0042` n `21`; unknown avg `0.8071` n `1268`
- 1h: commodity avg `-0.0906` n `13`; crypto_alt avg `-0.5355` n `240`; crypto_major avg `-0.5152` n `8`; equity avg `-0.164` n `169`; fx avg `-0.0004` n `6`; index avg `-0.0297` n `27`; metal avg `0.0505` n `21`; unknown avg `3.7123` n `1252`
- 4h: commodity avg `-0.2688` n `13`; crypto_alt avg `-0.6856` n `240`; crypto_major avg `-0.8555` n `8`; equity avg `-0.2388` n `169`; fx avg `-0.0117` n `6`; index avg `-0.0861` n `27`; metal avg `-0.0988` n `21`; unknown avg `2.8775` n `1232`
- 24h: commodity avg `-0.2689` n `13`; crypto_alt avg `-2.7928` n `240`; crypto_major avg `-3.3222` n `8`; equity avg `-4.2016` n `169`; fx avg `-0.1546` n `6`; index avg `-0.5709` n `27`; metal avg `-1.3755` n `21`; unknown avg `585.916` n `996`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1859`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1605`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1381`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1377`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1207`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.117`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1009`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
