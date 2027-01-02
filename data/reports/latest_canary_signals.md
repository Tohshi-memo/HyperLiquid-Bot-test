# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T21:52:33.089152+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.47` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0306` n `13`; crypto_alt avg `0.1603` n `240`; crypto_major avg `0.2308` n `8`; equity avg `0.0012` n `212`; fx avg `0.0001` n `6`; index avg `0.0` n `27`; metal avg `-0.0006` n `21`; unknown avg `1.416` n `1558`
- 1h: commodity avg `0.0253` n `13`; crypto_alt avg `-0.1802` n `240`; crypto_major avg `-0.0648` n `8`; equity avg `-0.0289` n `212`; fx avg `-0.0073` n `6`; index avg `-0.0175` n `27`; metal avg `-0.0069` n `21`; unknown avg `0.3611` n `1354`
- 4h: commodity avg `0.2034` n `13`; crypto_alt avg `-0.1565` n `240`; crypto_major avg `0.2255` n `8`; equity avg `0.0439` n `212`; fx avg `-0.0063` n `6`; index avg `0.0111` n `27`; metal avg `-0.0276` n `21`; unknown avg `0.1152` n `1282`
- 24h: commodity avg `2.1304` n `13`; crypto_alt avg `-2.583` n `240`; crypto_major avg `-1.4602` n `8`; equity avg `-1.7145` n `212`; fx avg `-0.0512` n `6`; index avg `-0.2553` n `27`; metal avg `-0.1722` n `21`; unknown avg `154.3816` n `1057`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2164`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1718`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1495`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1399`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1382`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1315`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1243`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.119`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1039`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0981`, n `668`, weak_sample_signal
