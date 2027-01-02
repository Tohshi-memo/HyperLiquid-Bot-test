# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T23:07:34.988916+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.04` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0466` n `13`; crypto_alt avg `0.0538` n `240`; crypto_major avg `-0.0167` n `8`; equity avg `-0.0223` n `212`; fx avg `0.0034` n `6`; index avg `-0.0027` n `27`; metal avg `-0.0041` n `21`; unknown avg `0.6006` n `1526`
- 1h: commodity avg `0.089` n `13`; crypto_alt avg `0.0443` n `240`; crypto_major avg `-0.0475` n `8`; equity avg `-0.0173` n `212`; fx avg `0.0027` n `6`; index avg `0.0002` n `27`; metal avg `-0.0029` n `21`; unknown avg `0.5193` n `1512`
- 4h: commodity avg `0.334` n `13`; crypto_alt avg `-0.0767` n `240`; crypto_major avg `0.3696` n `8`; equity avg `0.0487` n `212`; fx avg `-0.0057` n `6`; index avg `0.0208` n `27`; metal avg `0.0235` n `21`; unknown avg `3.4417` n `1276`
- 24h: commodity avg `1.8718` n `13`; crypto_alt avg `-1.601` n `240`; crypto_major avg `-0.6923` n `8`; equity avg `-1.325` n `212`; fx avg `-0.0344` n `6`; index avg `-0.1956` n `27`; metal avg `-0.1363` n `21`; unknown avg `160.0022` n `1025`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2362`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1693`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1534`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1485`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1436`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1287`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1228`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1199`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1053`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1015`, n `668`, weak_sample_signal
