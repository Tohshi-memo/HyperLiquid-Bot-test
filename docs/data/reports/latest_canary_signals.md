# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T11:07:45.934216+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.82` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.1126` n `13`; crypto_alt avg `0.0732` n `240`; crypto_major avg `0.2063` n `8`; equity avg `0.0499` n `212`; fx avg `0.0053` n `6`; index avg `0.0075` n `27`; metal avg `0.0025` n `21`; unknown avg `0.0044` n `1522`
- 1h: commodity avg `0.177` n `13`; crypto_alt avg `0.4627` n `240`; crypto_major avg `0.3844` n `8`; equity avg `0.1634` n `212`; fx avg `0.0051` n `6`; index avg `0.0247` n `27`; metal avg `0.0209` n `21`; unknown avg `0.3541` n `1523`
- 4h: commodity avg `0.9665` n `13`; crypto_alt avg `0.1454` n `240`; crypto_major avg `0.231` n `8`; equity avg `-0.2054` n `212`; fx avg `-0.0153` n `6`; index avg `-0.0388` n `27`; metal avg `-0.0034` n `21`; unknown avg `2.9838` n `1361`
- 24h: commodity avg `2.6807` n `13`; crypto_alt avg `-4.6436` n `240`; crypto_major avg `-4.2176` n `8`; equity avg `-2.1724` n `212`; fx avg `-0.0259` n `6`; index avg `-0.3184` n `27`; metal avg `-0.2193` n `21`; unknown avg `1.8919` n `1055`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3184`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1774`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1716`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1617`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1589`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1484`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1427`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1273`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1208`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1134`, n `668`, weak_sample_signal
