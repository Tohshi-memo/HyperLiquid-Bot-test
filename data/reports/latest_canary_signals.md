# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T21:37:32.536421+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.43` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0099` n `13`; crypto_alt avg `0.1242` n `240`; crypto_major avg `0.0461` n `8`; equity avg `-0.0374` n `212`; fx avg `0.0012` n `6`; index avg `-0.0019` n `27`; metal avg `-0.0028` n `21`; unknown avg `1.6702` n `1496`
- 1h: commodity avg `-0.0055` n `13`; crypto_alt avg `0.4177` n `240`; crypto_major avg `0.4821` n `8`; equity avg `-0.0962` n `212`; fx avg `-0.0087` n `6`; index avg `-0.0011` n `27`; metal avg `-0.039` n `21`; unknown avg `5.6573` n `1254`
- 4h: commodity avg `0.0123` n `13`; crypto_alt avg `0.8087` n `240`; crypto_major avg `0.8276` n `8`; equity avg `0.6292` n `212`; fx avg `-0.0042` n `6`; index avg `0.0585` n `27`; metal avg `0.0017` n `21`; unknown avg `3.0648` n `1236`
- 24h: commodity avg `0.8491` n `13`; crypto_alt avg `0.5132` n `240`; crypto_major avg `1.5109` n `8`; equity avg `-0.9507` n `212`; fx avg `-0.1268` n `6`; index avg `-0.1268` n `27`; metal avg `1.2941` n `21`; unknown avg `2.6421` n `1123`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1527`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.146`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1409`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1405`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1306`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1189`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1135`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.11`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1064`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
