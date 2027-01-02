# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T22:37:53.358962+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.26` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0005` n `13`; crypto_alt avg `0.0642` n `240`; crypto_major avg `0.0765` n `8`; equity avg `0.0135` n `212`; fx avg `0.0016` n `6`; index avg `0.0007` n `27`; metal avg `-0.0009` n `21`; unknown avg `1.2938` n `1550`
- 1h: commodity avg `0.2135` n `13`; crypto_alt avg `0.1859` n `240`; crypto_major avg `0.3782` n `8`; equity avg `0.0413` n `212`; fx avg `0.0009` n `6`; index avg `0.0059` n `27`; metal avg `0.0217` n `21`; unknown avg `1.2977` n `1492`
- 4h: commodity avg `0.4629` n `13`; crypto_alt avg `-0.4124` n `240`; crypto_major avg `-0.046` n `8`; equity avg `0.0412` n `212`; fx avg `-0.0034` n `6`; index avg `0.0115` n `27`; metal avg `0.0007` n `21`; unknown avg `3.2259` n `1292`
- 24h: commodity avg `2.0127` n `13`; crypto_alt avg `-2.3866` n `240`; crypto_major avg `-1.2525` n `8`; equity avg `-1.698` n `212`; fx avg `-0.0399` n `6`; index avg `-0.2524` n `27`; metal avg `-0.1549` n `21`; unknown avg `156.832` n `1043`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2318`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1702`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1527`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1462`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1425`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1297`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1231`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1192`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1044`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1001`, n `668`, weak_sample_signal
