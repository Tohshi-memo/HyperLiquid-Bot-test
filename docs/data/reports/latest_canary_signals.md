# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T17:37:32.862949+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.69` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.2055` n `13`; crypto_alt avg `0.2382` n `240`; crypto_major avg `0.1664` n `8`; equity avg `0.0801` n `212`; fx avg `-0.003` n `6`; index avg `0.0083` n `27`; metal avg `0.0123` n `21`; unknown avg `0.3112` n `1558`
- 1h: commodity avg `-0.3681` n `13`; crypto_alt avg `0.7925` n `240`; crypto_major avg `0.7534` n `8`; equity avg `0.2045` n `212`; fx avg `-0.0034` n `6`; index avg `0.0139` n `27`; metal avg `0.0683` n `21`; unknown avg `33.6406` n `1536`
- 4h: commodity avg `-0.4337` n `13`; crypto_alt avg `0.1406` n `240`; crypto_major avg `-0.2573` n `8`; equity avg `-0.344` n `212`; fx avg `-0.0128` n `6`; index avg `-0.0664` n `27`; metal avg `-0.0786` n `21`; unknown avg `4.4256` n `1510`
- 24h: commodity avg `2.3947` n `13`; crypto_alt avg `-5.3405` n `240`; crypto_major avg `-4.8591` n `8`; equity avg `-2.3631` n `212`; fx avg `-0.0554` n `6`; index avg `-0.3355` n `27`; metal avg `-0.22` n `21`; unknown avg `2.114` n `1055`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2496`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.181`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1617`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1497`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1469`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1448`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1394`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1085`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0986`, n `668`, weak_sample_signal
