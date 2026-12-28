# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T16:37:30.965346+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.14` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.079` n `13`; crypto_alt avg `-0.1149` n `240`; crypto_major avg `0.0472` n `8`; equity avg `0.1507` n `206`; fx avg `-0.0046` n `6`; index avg `0.0089` n `27`; metal avg `-0.0562` n `21`; unknown avg `0.1629` n `1370`
- 1h: commodity avg `-0.0456` n `13`; crypto_alt avg `-0.7102` n `240`; crypto_major avg `-0.4139` n `8`; equity avg `-0.2635` n `206`; fx avg `-0.0091` n `6`; index avg `-0.0229` n `27`; metal avg `-0.1109` n `21`; unknown avg `66.83` n `1296`
- 4h: commodity avg `-0.575` n `13`; crypto_alt avg `-0.6835` n `240`; crypto_major avg `-0.115` n `8`; equity avg `0.6488` n `206`; fx avg `-0.0391` n `6`; index avg `0.0682` n `27`; metal avg `-0.0381` n `21`; unknown avg `67.3306` n `1296`
- 24h: commodity avg `-0.9361` n `13`; crypto_alt avg `-3.9104` n `240`; crypto_major avg `-2.8546` n `8`; equity avg `-1.7849` n `206`; fx avg `0.0659` n `6`; index avg `-0.1029` n `27`; metal avg `-0.533` n `21`; unknown avg `1.914` n `981`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1836`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1344`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.123`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1228`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1084`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0961`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
