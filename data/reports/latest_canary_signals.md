# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T17:37:30.872560+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0039` n `13`; crypto_alt avg `-0.0426` n `240`; crypto_major avg `-0.083` n `8`; equity avg `-0.0057` n `212`; fx avg `-0.0057` n `6`; index avg `0.0003` n `27`; metal avg `-0.0028` n `21`; unknown avg `12.9696` n `1503`
- 1h: commodity avg `0.0227` n `13`; crypto_alt avg `0.3546` n `240`; crypto_major avg `0.5669` n `8`; equity avg `0.0721` n `212`; fx avg `-0.0077` n `6`; index avg `0.0086` n `27`; metal avg `-0.0081` n `21`; unknown avg `3.4134` n `1481`
- 4h: commodity avg `0.0416` n `13`; crypto_alt avg `0.2145` n `240`; crypto_major avg `0.0715` n `8`; equity avg `-0.0916` n `212`; fx avg `0.0115` n `6`; index avg `-0.0316` n `27`; metal avg `0.0116` n `21`; unknown avg `8.5617` n `1461`
- 24h: commodity avg `-0.0835` n `13`; crypto_alt avg `2.9153` n `240`; crypto_major avg `1.9701` n `8`; equity avg `0.7702` n `212`; fx avg `0.0328` n `6`; index avg `0.072` n `27`; metal avg `-0.0256` n `21`; unknown avg `0.4367` n `1058`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.153`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1438`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1432`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1395`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.129`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1259`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1219`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1171`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0974`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
