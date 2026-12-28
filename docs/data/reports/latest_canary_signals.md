# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T04:37:34.520428+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.88` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.0746` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0013` n `13`; crypto_alt avg `0.2201` n `240`; crypto_major avg `0.1693` n `8`; equity avg `-0.0856` n `206`; fx avg `0.0196` n `6`; index avg `-0.0082` n `27`; metal avg `0.0968` n `21`; unknown avg `0.9643` n `1380`
- 1h: commodity avg `0.0817` n `13`; crypto_alt avg `-0.2549` n `240`; crypto_major avg `-0.2327` n `8`; equity avg `-0.243` n `206`; fx avg `0.0009` n `6`; index avg `-0.02` n `27`; metal avg `0.0919` n `21`; unknown avg `0.6375` n `1338`
- 4h: commodity avg `0.1117` n `13`; crypto_alt avg `-1.022` n `240`; crypto_major avg `-1.1376` n `8`; equity avg `-0.8006` n `206`; fx avg `-0.0045` n `6`; index avg `-0.063` n `27`; metal avg `-0.1452` n `21`; unknown avg `0.8761` n `1303`
- 24h: commodity avg `-0.3639` n `13`; crypto_alt avg `-2.1431` n `240`; crypto_major avg `-1.4824` n `8`; equity avg `-1.0371` n `206`; fx avg `0.0451` n `6`; index avg `-0.0973` n `27`; metal avg `-0.267` n `21`; unknown avg `157.0263` n `1103`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1609`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1599`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0847`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
