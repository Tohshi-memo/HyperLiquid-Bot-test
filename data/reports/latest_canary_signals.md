# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T06:22:26.342135+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.97` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0037` n `13`; crypto_alt avg `0.1997` n `240`; crypto_major avg `0.0815` n `8`; equity avg `0.0015` n `212`; fx avg `0.0053` n `6`; index avg `0.0027` n `27`; metal avg `0.0399` n `21`; unknown avg `0.2356` n `1501`
- 1h: commodity avg `0.2942` n `13`; crypto_alt avg `0.091` n `240`; crypto_major avg `-0.0203` n `8`; equity avg `-0.2111` n `212`; fx avg `0.0071` n `6`; index avg `-0.0503` n `27`; metal avg `0.0201` n `21`; unknown avg `0.9046` n `1455`
- 4h: commodity avg `0.5371` n `13`; crypto_alt avg `-0.5443` n `240`; crypto_major avg `-0.6953` n `8`; equity avg `-0.6739` n `212`; fx avg `0.0103` n `6`; index avg `-0.063` n `27`; metal avg `-0.006` n `21`; unknown avg `2.764` n `1429`
- 24h: commodity avg `1.7121` n `13`; crypto_alt avg `-3.5257` n `240`; crypto_major avg `-3.419` n `8`; equity avg `-1.7716` n `212`; fx avg `-0.0196` n `6`; index avg `-0.2545` n `27`; metal avg `-0.1722` n `21`; unknown avg `1.7608` n `1111`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2399`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1539`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1441`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1401`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1324`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1324`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1256`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1254`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1242`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1207`, n `668`, weak_sample_signal
