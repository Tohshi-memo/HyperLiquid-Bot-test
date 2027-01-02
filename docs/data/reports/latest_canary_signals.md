# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T18:37:36.389002+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.17` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.1583` n `13`; crypto_alt avg `-0.0614` n `240`; crypto_major avg `-0.0516` n `8`; equity avg `0.0273` n `212`; fx avg `-0.0013` n `6`; index avg `0.0057` n `27`; metal avg `0.0086` n `21`; unknown avg `5.6609` n `1554`
- 1h: commodity avg `-0.054` n `13`; crypto_alt avg `0.71` n `240`; crypto_major avg `0.8332` n `8`; equity avg `0.1685` n `212`; fx avg `-0.0001` n `6`; index avg `0.0186` n `27`; metal avg `0.0128` n `21`; unknown avg `7.9532` n `1464`
- 4h: commodity avg `-0.5128` n `13`; crypto_alt avg `0.9518` n `240`; crypto_major avg `1.1136` n `8`; equity avg `0.1757` n `212`; fx avg `0.0004` n `6`; index avg `0.0007` n `27`; metal avg `-0.0091` n `21`; unknown avg `11.0144` n `1442`
- 24h: commodity avg `2.1749` n `13`; crypto_alt avg `-4.1318` n `240`; crypto_major avg `-3.6887` n `8`; equity avg `-2.1612` n `212`; fx avg `-0.0594` n `6`; index avg `-0.3183` n `27`; metal avg `-0.2257` n `21`; unknown avg `158.2497` n `1043`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2202`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1739`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.149`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1366`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1361`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1238`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1185`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1013`, n `668`, weak_sample_signal
