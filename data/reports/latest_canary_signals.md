# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T06:07:29.005890+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.51` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0011` n `13`; crypto_alt avg `0.0104` n `240`; crypto_major avg `0.085` n `8`; equity avg `-0.057` n `212`; fx avg `-0.0042` n `6`; index avg `0.0043` n `27`; metal avg `-0.0017` n `21`; unknown avg `0.0228` n `1465`
- 1h: commodity avg `0.0095` n `13`; crypto_alt avg `-0.0233` n `240`; crypto_major avg `0.092` n `8`; equity avg `-0.0174` n `212`; fx avg `-0.0028` n `6`; index avg `0.0043` n `27`; metal avg `-0.0124` n `21`; unknown avg `-0.0566` n `1461`
- 4h: commodity avg `-0.0328` n `13`; crypto_alt avg `0.0862` n `240`; crypto_major avg `0.0548` n `8`; equity avg `0.1809` n `212`; fx avg `-0.0034` n `6`; index avg `0.0353` n `27`; metal avg `0.0416` n `21`; unknown avg `1.2196` n `1441`
- 24h: commodity avg `0.3576` n `13`; crypto_alt avg `-2.3964` n `240`; crypto_major avg `-2.6422` n `8`; equity avg `-1.1355` n `212`; fx avg `0.024` n `6`; index avg `-0.1042` n `27`; metal avg `-0.0045` n `21`; unknown avg `0.51` n `1065`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1425`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1378`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1237`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1236`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1232`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1227`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0909`, n `668`, weak_sample_signal
