# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T14:07:36.433791+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.85` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0318` n `13`; crypto_alt avg `-0.1126` n `240`; crypto_major avg `-0.2535` n `8`; equity avg `-0.1014` n `212`; fx avg `0.0041` n `6`; index avg `-0.0114` n `27`; metal avg `-0.0264` n `21`; unknown avg `1.7411` n `1530`
- 1h: commodity avg `-0.0056` n `13`; crypto_alt avg `0.0531` n `240`; crypto_major avg `-0.1928` n `8`; equity avg `-0.064` n `212`; fx avg `0.0508` n `6`; index avg `-0.0053` n `27`; metal avg `-0.0043` n `21`; unknown avg `0.0849` n `1530`
- 4h: commodity avg `0.3963` n `13`; crypto_alt avg `0.2999` n `240`; crypto_major avg `-0.1036` n `8`; equity avg `0.0314` n `212`; fx avg `-0.0032` n `6`; index avg `0.0162` n `27`; metal avg `0.0469` n `21`; unknown avg `1.1296` n `1501`
- 24h: commodity avg `3.0045` n `13`; crypto_alt avg `-5.2924` n `240`; crypto_major avg `-4.8034` n `8`; equity avg `-2.2672` n `212`; fx avg `-0.0471` n `6`; index avg `-0.3302` n `27`; metal avg `-0.158` n `21`; unknown avg `2.2055` n `1055`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3257`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1981`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1926`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.184`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1707`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1433`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1392`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.126`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1111`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
