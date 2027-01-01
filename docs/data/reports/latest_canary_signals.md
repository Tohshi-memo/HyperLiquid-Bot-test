# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T05:37:29.033735+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.5` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0061` n `13`; crypto_alt avg `-0.0532` n `240`; crypto_major avg `-0.0393` n `8`; equity avg `0.0226` n `212`; fx avg `0.0015` n `6`; index avg `0.001` n `27`; metal avg `-0.0121` n `21`; unknown avg `2.1285` n `1503`
- 1h: commodity avg `-0.0086` n `13`; crypto_alt avg `-0.0775` n `240`; crypto_major avg `-0.0247` n `8`; equity avg `0.0688` n `212`; fx avg `-0.0001` n `6`; index avg `0.0121` n `27`; metal avg `-0.0` n `21`; unknown avg `0.2704` n `1477`
- 4h: commodity avg `-0.0525` n `13`; crypto_alt avg `0.22` n `240`; crypto_major avg `0.1621` n `8`; equity avg `0.3124` n `212`; fx avg `0.012` n `6`; index avg `0.0406` n `27`; metal avg `0.0359` n `21`; unknown avg `1.5892` n `1457`
- 24h: commodity avg `0.366` n `13`; crypto_alt avg `-2.3708` n `240`; crypto_major avg `-2.7053` n `8`; equity avg `-1.07` n `212`; fx avg `0.0106` n `6`; index avg `-0.1129` n `27`; metal avg `0.0358` n `21`; unknown avg `0.5218` n `1067`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1426`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1419`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1378`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1284`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1248`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1225`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1224`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1168`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0909`, n `668`, weak_sample_signal
