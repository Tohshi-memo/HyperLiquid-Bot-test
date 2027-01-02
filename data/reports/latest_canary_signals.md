# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T11:37:29.565759+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.79` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.2011` n `13`; crypto_alt avg `-0.263` n `240`; crypto_major avg `-0.0416` n `8`; equity avg `-0.0927` n `212`; fx avg `-0.0016` n `6`; index avg `-0.0108` n `27`; metal avg `-0.0097` n `21`; unknown avg `0.5802` n `1548`
- 1h: commodity avg `0.2697` n `13`; crypto_alt avg `-0.1151` n `240`; crypto_major avg `0.1238` n `8`; equity avg `-0.0881` n `212`; fx avg `0.0027` n `6`; index avg `-0.0133` n `27`; metal avg `0.0272` n `21`; unknown avg `0.4575` n `1521`
- 4h: commodity avg `1.1099` n `13`; crypto_alt avg `0.0017` n `240`; crypto_major avg `0.4638` n `8`; equity avg `-0.1296` n `212`; fx avg `-0.0109` n `6`; index avg `-0.0385` n `27`; metal avg `0.013` n `21`; unknown avg `6.4577` n `1359`
- 24h: commodity avg `2.8983` n `13`; crypto_alt avg `-4.9329` n `240`; crypto_major avg `-4.024` n `8`; equity avg `-2.2137` n `212`; fx avg `-0.0202` n `6`; index avg `-0.3318` n `27`; metal avg `-0.1972` n `21`; unknown avg `1.9335` n `1053`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.326`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1853`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1802`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1691`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1656`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1462`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1407`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1271`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
