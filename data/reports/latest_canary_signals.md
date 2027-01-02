# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T07:52:33.743949+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.93` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0019` n `13`; crypto_alt avg `-0.2525` n `240`; crypto_major avg `-0.2035` n `8`; equity avg `-0.1068` n `212`; fx avg `0.0054` n `6`; index avg `-0.0107` n `27`; metal avg `-0.0201` n `21`; unknown avg `-0.0754` n `1503`
- 1h: commodity avg `-0.0136` n `13`; crypto_alt avg `-0.2425` n `240`; crypto_major avg `-0.3417` n `8`; equity avg `-0.3098` n `212`; fx avg `0.0029` n `6`; index avg `-0.0336` n `27`; metal avg `-0.0134` n `21`; unknown avg `7.7868` n `1479`
- 4h: commodity avg `0.5616` n `13`; crypto_alt avg `-0.804` n `240`; crypto_major avg `-1.015` n `8`; equity avg `-0.8965` n `212`; fx avg `0.0122` n `6`; index avg `-0.1039` n `27`; metal avg `-0.0014` n `21`; unknown avg `31.862` n `1429`
- 24h: commodity avg `1.6613` n `13`; crypto_alt avg `-4.6038` n `240`; crypto_major avg `-4.0576` n `8`; equity avg `-2.2826` n `212`; fx avg `-0.0117` n `6`; index avg `-0.3143` n `27`; metal avg `-0.2141` n `21`; unknown avg `3.9723` n `1109`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2295`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1514`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1494`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1394`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1361`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.126`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1242`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1194`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1186`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1145`, n `668`, weak_sample_signal
