# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T01:52:30.177138+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.76` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0963` n `13`; crypto_alt avg `0.3464` n `240`; crypto_major avg `0.5267` n `8`; equity avg `0.3276` n `169`; fx avg `-0.0028` n `6`; index avg `0.0307` n `27`; metal avg `-0.0058` n `21`; unknown avg `0.4714` n `1274`
- 1h: commodity avg `-0.0259` n `13`; crypto_alt avg `-0.2438` n `240`; crypto_major avg `0.0934` n `8`; equity avg `-0.0129` n `169`; fx avg `-0.0602` n `6`; index avg `0.0045` n `27`; metal avg `-0.2222` n `21`; unknown avg `0.6922` n `1264`
- 4h: commodity avg `-0.1109` n `13`; crypto_alt avg `-0.2737` n `240`; crypto_major avg `0.0821` n `8`; equity avg `-0.2936` n `169`; fx avg `0.0098` n `6`; index avg `-0.0215` n `27`; metal avg `-0.1549` n `21`; unknown avg `0.3757` n `1190`
- 24h: commodity avg `0.2076` n `13`; crypto_alt avg `0.5969` n `240`; crypto_major avg `1.125` n `8`; equity avg `0.0359` n `169`; fx avg `0.1302` n `6`; index avg `0.0963` n `27`; metal avg `-0.4715` n `21`; unknown avg `0.8856` n `1080`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1743`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1221`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1178`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1069`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.089`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
