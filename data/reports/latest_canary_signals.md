# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-03T00:07:34.255953+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1706` n `13`; crypto_alt avg `0.1294` n `240`; crypto_major avg `0.0717` n `8`; equity avg `0.0115` n `212`; fx avg `-0.0046` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0012` n `21`; unknown avg `0.1065` n `1518`
- 1h: commodity avg `-0.1063` n `13`; crypto_alt avg `0.009` n `240`; crypto_major avg `-0.0302` n `8`; equity avg `-0.0154` n `212`; fx avg `0.0` n `6`; index avg `-0.004` n `27`; metal avg `-0.0177` n `21`; unknown avg `1.5136` n `1516`
- 4h: commodity avg `0.0999` n `13`; crypto_alt avg `-0.1645` n `240`; crypto_major avg `0.1636` n `8`; equity avg `-0.0477` n `212`; fx avg `-0.005` n `6`; index avg `-0.0162` n `27`; metal avg `-0.0011` n `21`; unknown avg `4.0788` n `1282`
- 24h: commodity avg `1.7837` n `13`; crypto_alt avg `-1.2879` n `240`; crypto_major avg `-0.3566` n `8`; equity avg `-1.1352` n `212`; fx avg `-0.0423` n `6`; index avg `-0.1512` n `27`; metal avg `-0.1391` n `21`; unknown avg `160.3196` n `1025`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2354`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1674`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1521`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.148`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1418`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1279`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1215`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1205`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1056`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1042`, n `668`, weak_sample_signal
