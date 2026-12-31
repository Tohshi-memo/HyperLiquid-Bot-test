# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T14:23:02.681426+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.12` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.1054` n `13`; crypto_alt avg `-0.2109` n `240`; crypto_major avg `-0.1607` n `8`; equity avg `0.0251` n `209`; fx avg `-0.0197` n `6`; index avg `0.0065` n `27`; metal avg `0.1819` n `21`; unknown avg `-0.1563` n `1509`
- 1h: commodity avg `-0.121` n `13`; crypto_alt avg `-0.1473` n `240`; crypto_major avg `-0.0787` n `8`; equity avg `0.2656` n `209`; fx avg `0.0031` n `6`; index avg `0.0439` n `27`; metal avg `0.5475` n `21`; unknown avg `0.2735` n `1481`
- 4h: commodity avg `-0.2109` n `13`; crypto_alt avg `-0.1392` n `240`; crypto_major avg `0.5329` n `8`; equity avg `-0.1198` n `209`; fx avg `-0.083` n `6`; index avg `0.0147` n `27`; metal avg `0.5339` n `21`; unknown avg `2.8491` n `1463`
- 24h: commodity avg `0.4768` n `13`; crypto_alt avg `1.0976` n `240`; crypto_major avg `2.6476` n `8`; equity avg `-1.6256` n `209`; fx avg `-0.1063` n `6`; index avg `-0.1929` n `27`; metal avg `1.4049` n `21`; unknown avg `17.015` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1628`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1616`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1386`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1342`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1181`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1172`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1057`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1052`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1033`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
