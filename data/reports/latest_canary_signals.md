# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T02:52:29.334005+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.78` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.089` n `13`; crypto_alt avg `0.0615` n `240`; crypto_major avg `0.0738` n `8`; equity avg `-0.1301` n `169`; fx avg `-0.0151` n `6`; index avg `-0.0141` n `27`; metal avg `0.043` n `21`; unknown avg `-0.0017` n `1276`
- 1h: commodity avg `-0.0389` n `13`; crypto_alt avg `-0.726` n `240`; crypto_major avg `-0.966` n `8`; equity avg `-0.6721` n `169`; fx avg `0.0024` n `6`; index avg `-0.0517` n `27`; metal avg `0.0445` n `21`; unknown avg `4.9074` n `1262`
- 4h: commodity avg `-0.1489` n `13`; crypto_alt avg `-0.9442` n `240`; crypto_major avg `-0.9395` n `8`; equity avg `-0.9589` n `169`; fx avg `0.026` n `6`; index avg `-0.075` n `27`; metal avg `-0.1169` n `21`; unknown avg `3.9163` n `1196`
- 24h: commodity avg `0.2017` n `13`; crypto_alt avg `-0.5069` n `240`; crypto_major avg `-0.0108` n `8`; equity avg `-1.2969` n `169`; fx avg `0.1221` n `6`; index avg `-0.037` n `27`; metal avg `-0.4233` n `21`; unknown avg `0.799` n `1080`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.161`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1231`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1018`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0936`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
