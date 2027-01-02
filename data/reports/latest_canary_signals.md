# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T16:58:40.449687+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.63` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.052` n `13`; crypto_alt avg `-0.1052` n `240`; crypto_major avg `-0.039` n `8`; equity avg `-0.0127` n `212`; fx avg `-0.0032` n `6`; index avg `-0.0063` n `27`; metal avg `0.019` n `21`; unknown avg `7.9307` n `1558`
- 1h: commodity avg `-0.2994` n `13`; crypto_alt avg `-0.6701` n `240`; crypto_major avg `-0.7059` n `8`; equity avg `-0.0488` n `212`; fx avg `-0.0005` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0588` n `21`; unknown avg `7.2683` n `1516`
- 4h: commodity avg `-0.1946` n `13`; crypto_alt avg `-0.6709` n `240`; crypto_major avg `-0.8355` n `8`; equity avg `-0.4057` n `212`; fx avg `-0.0235` n `6`; index avg `-0.0617` n `27`; metal avg `-0.093` n `21`; unknown avg `4.3108` n `1512`
- 24h: commodity avg `2.7609` n `13`; crypto_alt avg `-5.8556` n `240`; crypto_major avg `-5.0939` n `8`; equity avg `-2.4839` n `212`; fx avg `-0.0643` n `6`; index avg `-0.3473` n `27`; metal avg `-0.2835` n `21`; unknown avg `2.9937` n `1053`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2848`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1906`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1783`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1688`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.16`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.149`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1438`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1191`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1143`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.102`, n `668`, weak_sample_signal
