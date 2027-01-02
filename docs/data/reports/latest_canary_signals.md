# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T20:52:27.622374+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.84` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0337` n `13`; crypto_alt avg `0.1861` n `240`; crypto_major avg `0.236` n `8`; equity avg `0.0109` n `212`; fx avg `-0.0004` n `6`; index avg `0.0021` n `27`; metal avg `0.011` n `21`; unknown avg `3.9534` n `1558`
- 1h: commodity avg `-0.0473` n `13`; crypto_alt avg `0.1619` n `240`; crypto_major avg `0.4912` n `8`; equity avg `0.0772` n `212`; fx avg `-0.0038` n `6`; index avg `0.0154` n `27`; metal avg `0.0124` n `21`; unknown avg `27.1999` n `1514`
- 4h: commodity avg `-0.1191` n `13`; crypto_alt avg `1.3621` n `240`; crypto_major avg `1.5049` n `8`; equity avg `0.4169` n `212`; fx avg `0.0028` n `6`; index avg `0.0621` n `27`; metal avg `0.0476` n `21`; unknown avg `32.4968` n `1438`
- 24h: commodity avg `2.0039` n `13`; crypto_alt avg `-4.014` n `240`; crypto_major avg `-3.3609` n `8`; equity avg `-2.0834` n `212`; fx avg `-0.0562` n `6`; index avg `-0.2816` n `27`; metal avg `-0.2081` n `21`; unknown avg `158.6723` n `1037`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2309`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1728`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1522`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1438`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1417`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.126`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1221`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1195`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1048`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1041`, n `668`, weak_sample_signal
