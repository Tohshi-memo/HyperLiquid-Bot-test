# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T04:22:30.055299+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.77` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.005` n `13`; crypto_alt avg `-0.0373` n `240`; crypto_major avg `-0.0425` n `8`; equity avg `-0.0165` n `212`; fx avg `-0.0056` n `6`; index avg `-0.0034` n `27`; metal avg `0.0028` n `21`; unknown avg `2.9169` n `1505`
- 1h: commodity avg `-0.016` n `13`; crypto_alt avg `-0.0017` n `240`; crypto_major avg `-0.1837` n `8`; equity avg `0.0339` n `212`; fx avg `-0.0123` n `6`; index avg `0.0071` n `27`; metal avg `0.0043` n `21`; unknown avg `1.6554` n `1461`
- 4h: commodity avg `-0.0333` n `13`; crypto_alt avg `0.3023` n `240`; crypto_major avg `-0.1213` n `8`; equity avg `0.265` n `212`; fx avg `0.0182` n `6`; index avg `0.0229` n `27`; metal avg `-0.0275` n `21`; unknown avg `1.7779` n `1457`
- 24h: commodity avg `0.3695` n `13`; crypto_alt avg `-2.1465` n `240`; crypto_major avg `-2.4711` n `8`; equity avg `-1.2296` n `212`; fx avg `0.0014` n `6`; index avg `-0.1444` n `27`; metal avg `-0.1349` n `21`; unknown avg `0.6027` n `1069`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1477`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1432`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1408`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1323`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.125`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1211`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1199`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1161`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.091`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
