# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T12:52:27.489677+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.89` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0495` n `13`; crypto_alt avg `-0.0326` n `240`; crypto_major avg `-0.0212` n `8`; equity avg `-0.0072` n `212`; fx avg `-0.004` n `6`; index avg `0.0015` n `27`; metal avg `-0.0132` n `21`; unknown avg `0.2653` n `1554`
- 1h: commodity avg `0.1294` n `13`; crypto_alt avg `-0.1329` n `240`; crypto_major avg `-0.2915` n `8`; equity avg `-0.057` n `212`; fx avg `0.0083` n `6`; index avg `0.0047` n `27`; metal avg `-0.0132` n `21`; unknown avg `6.9256` n `1506`
- 4h: commodity avg `0.7849` n `13`; crypto_alt avg `0.1391` n `240`; crypto_major avg `0.3095` n `8`; equity avg `0.152` n `212`; fx avg `0.0056` n `6`; index avg `0.0284` n `27`; metal avg `0.0618` n `21`; unknown avg `10.1301` n `1499`
- 24h: commodity avg `2.9323` n `13`; crypto_alt avg `-5.0246` n `240`; crypto_major avg `-4.154` n `8`; equity avg `-2.2088` n `212`; fx avg `-0.0242` n `6`; index avg `-0.3199` n `27`; metal avg `-0.172` n `21`; unknown avg `1.8817` n `1053`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3317`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1966`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1923`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1843`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1704`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1459`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1413`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1268`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1127`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1125`, n `668`, weak_sample_signal
