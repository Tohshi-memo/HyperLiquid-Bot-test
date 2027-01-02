# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T18:52:26.358267+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.14` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.094` n `13`; crypto_alt avg `-0.0891` n `240`; crypto_major avg `-0.1943` n `8`; equity avg `-0.0271` n `212`; fx avg `0.0029` n `6`; index avg `-0.0095` n `27`; metal avg `-0.0094` n `21`; unknown avg `1.3811` n `1556`
- 1h: commodity avg `0.0204` n `13`; crypto_alt avg `0.1896` n `240`; crypto_major avg `0.2228` n `8`; equity avg `0.0155` n `212`; fx avg `0.0008` n `6`; index avg `-0.004` n `27`; metal avg `-0.0155` n `21`; unknown avg `4.2211` n `1488`
- 4h: commodity avg `-0.5804` n `13`; crypto_alt avg `0.9314` n `240`; crypto_major avg `1.162` n `8`; equity avg `0.1831` n `212`; fx avg `0.0068` n `6`; index avg `0.0088` n `27`; metal avg `-0.0044` n `21`; unknown avg `13.9633` n `1446`
- 24h: commodity avg `2.2426` n `13`; crypto_alt avg `-4.2227` n `240`; crypto_major avg `-3.9088` n `8`; equity avg `-2.1978` n `212`; fx avg `-0.0539` n `6`; index avg `-0.3259` n `27`; metal avg `-0.2445` n `21`; unknown avg `158.6172` n `1043`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2198`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.174`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1492`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.137`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1363`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1236`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1186`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1065`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1013`, n `668`, weak_sample_signal
