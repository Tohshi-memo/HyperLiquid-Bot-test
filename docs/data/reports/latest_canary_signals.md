# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T07:07:37.223272+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.32` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0057` n `13`; crypto_alt avg `-0.024` n `240`; crypto_major avg `-0.1262` n `8`; equity avg `-0.0271` n `212`; fx avg `0.0009` n `6`; index avg `0.0` n `27`; metal avg `-0.0067` n `21`; unknown avg `0.335` n `1481`
- 1h: commodity avg `-0.005` n `13`; crypto_alt avg `0.6772` n `240`; crypto_major avg `0.2623` n `8`; equity avg `0.0121` n `212`; fx avg `-0.0026` n `6`; index avg `0.0003` n `27`; metal avg `0.0113` n `21`; unknown avg `0.3918` n `1477`
- 4h: commodity avg `-0.0085` n `13`; crypto_alt avg `0.3364` n `240`; crypto_major avg `-0.0682` n `8`; equity avg `0.111` n `212`; fx avg `-0.0207` n `6`; index avg `0.0264` n `27`; metal avg `0.0157` n `21`; unknown avg `0.373` n `1435`
- 24h: commodity avg `0.304` n `13`; crypto_alt avg `-1.3534` n `240`; crypto_major avg `-1.8638` n `8`; equity avg `-0.7184` n `212`; fx avg `0.0045` n `6`; index avg `-0.0738` n `27`; metal avg `-0.0119` n `21`; unknown avg `0.0172` n `1062`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1431`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1419`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1389`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1263`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1247`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1197`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1184`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
