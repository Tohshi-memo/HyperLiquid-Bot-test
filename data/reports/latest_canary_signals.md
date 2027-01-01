# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T15:07:30.212032+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0056` n `13`; crypto_alt avg `-0.1436` n `240`; crypto_major avg `0.0353` n `8`; equity avg `0.0139` n `212`; fx avg `0.0039` n `6`; index avg `-0.0001` n `27`; metal avg `0.0123` n `21`; unknown avg `0.5717` n `1483`
- 1h: commodity avg `0.0308` n `13`; crypto_alt avg `-0.6256` n `240`; crypto_major avg `-0.6418` n `8`; equity avg `-0.0373` n `212`; fx avg `-0.0001` n `6`; index avg `-0.0301` n `27`; metal avg `0.0049` n `21`; unknown avg `3.851` n `1479`
- 4h: commodity avg `-0.0443` n `13`; crypto_alt avg `-0.0814` n `240`; crypto_major avg `-0.5107` n `8`; equity avg `-0.0728` n `212`; fx avg `0.0128` n `6`; index avg `-0.0265` n `27`; metal avg `-0.0308` n `21`; unknown avg `1.7518` n `1465`
- 24h: commodity avg `-0.0895` n `13`; crypto_alt avg `-0.0233` n `240`; crypto_major avg `-1.1329` n `8`; equity avg `-0.4897` n `212`; fx avg `-0.0086` n `6`; index avg `-0.1149` n `27`; metal avg `-0.4166` n `21`; unknown avg `0.2077` n `1060`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1473`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1358`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1357`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1298`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1275`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1241`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.113`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0921`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0909`, n `668`, weak_sample_signal
