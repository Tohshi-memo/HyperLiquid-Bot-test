# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T07:37:25.414155+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.96` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0044` n `13`; crypto_alt avg `-0.196` n `240`; crypto_major avg `-0.269` n `8`; equity avg `-0.0842` n `212`; fx avg `0.0008` n `6`; index avg `-0.0027` n `27`; metal avg `0.0029` n `21`; unknown avg `7.3489` n `1505`
- 1h: commodity avg `-0.0146` n `13`; crypto_alt avg `-0.248` n `240`; crypto_major avg `-0.3002` n `8`; equity avg `-0.3413` n `212`; fx avg `-0.0026` n `6`; index avg `-0.0317` n `27`; metal avg `-0.024` n `21`; unknown avg `9.5961` n `1479`
- 4h: commodity avg `0.6087` n `13`; crypto_alt avg `-0.6207` n `240`; crypto_major avg `-0.8699` n `8`; equity avg `-0.8991` n `212`; fx avg `0.0094` n `6`; index avg `-0.1017` n `27`; metal avg `0.0162` n `21`; unknown avg `5.3504` n `1429`
- 24h: commodity avg `1.6663` n `13`; crypto_alt avg `-4.3541` n `240`; crypto_major avg `-3.7446` n `8`; equity avg `-2.1625` n `212`; fx avg `-0.0174` n `6`; index avg `-0.3015` n `27`; metal avg `-0.1911` n `21`; unknown avg `2.9351` n `1109`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2316`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1514`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1472`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1396`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1333`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1275`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1247`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1198`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
