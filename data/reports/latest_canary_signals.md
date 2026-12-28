# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T12:07:34.273864+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.54` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.069` n `13`; crypto_alt avg `0.0848` n `240`; crypto_major avg `0.0335` n `8`; equity avg `-0.1011` n `206`; fx avg `0.0092` n `6`; index avg `-0.0157` n `27`; metal avg `0.0213` n `21`; unknown avg `0.3398` n `1332`
- 1h: commodity avg `0.0447` n `13`; crypto_alt avg `0.34` n `240`; crypto_major avg `-0.0342` n `8`; equity avg `-0.2612` n `206`; fx avg `-0.0089` n `6`; index avg `-0.0296` n `27`; metal avg `-0.0172` n `21`; unknown avg `0.299` n `1268`
- 4h: commodity avg `0.1477` n `13`; crypto_alt avg `0.417` n `240`; crypto_major avg `0.2492` n `8`; equity avg `0.1344` n `206`; fx avg `0.0121` n `6`; index avg `-0.0023` n `27`; metal avg `0.0261` n `21`; unknown avg `4.554` n `1198`
- 24h: commodity avg `-0.3451` n `13`; crypto_alt avg `-3.4727` n `240`; crypto_major avg `-3.0562` n `8`; equity avg `-2.2585` n `206`; fx avg `0.0997` n `6`; index avg `-0.1758` n `27`; metal avg `-0.3906` n `21`; unknown avg `4.7004` n `997`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1254`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1106`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1053`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1041`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.094`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0923`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0693`, n `668`, weak_sample_signal
