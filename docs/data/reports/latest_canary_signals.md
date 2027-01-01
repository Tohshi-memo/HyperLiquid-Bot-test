# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T04:07:23.576921+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.76` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0098` n `13`; crypto_alt avg `-0.0078` n `240`; crypto_major avg `0.0085` n `8`; equity avg `0.0495` n `212`; fx avg `-0.0023` n `6`; index avg `0.005` n `27`; metal avg `-0.0063` n `21`; unknown avg `-0.241` n `1463`
- 1h: commodity avg `-0.011` n `13`; crypto_alt avg `-0.0736` n `240`; crypto_major avg `-0.2792` n `8`; equity avg `0.0705` n `212`; fx avg `-0.0044` n `6`; index avg `0.0126` n `27`; metal avg `0.0014` n `21`; unknown avg `-0.0676` n `1465`
- 4h: commodity avg `-0.1041` n `13`; crypto_alt avg `0.3628` n `240`; crypto_major avg `-0.0667` n `8`; equity avg `0.262` n `212`; fx avg `0.0232` n `6`; index avg `0.024` n `27`; metal avg `-0.0281` n `21`; unknown avg `0.4237` n `1417`
- 24h: commodity avg `0.3499` n `13`; crypto_alt avg `-2.1028` n `240`; crypto_major avg `-2.3685` n `8`; equity avg `-1.2352` n `212`; fx avg `0.0122` n `6`; index avg `-0.1339` n `27`; metal avg `-0.133` n `21`; unknown avg `0.7183` n `1069`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1482`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1437`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1405`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1328`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1257`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1206`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1194`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.116`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0909`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0902`, n `668`, weak_sample_signal
