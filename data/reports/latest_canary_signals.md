# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T04:37:24.912974+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.15` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0013` n `13`; crypto_alt avg `-0.2209` n `240`; crypto_major avg `-0.2092` n `8`; equity avg `-0.281` n `212`; fx avg `0.002` n `6`; index avg `-0.0038` n `27`; metal avg `0.0008` n `21`; unknown avg `1.961` n `1507`
- 1h: commodity avg `0.2307` n `13`; crypto_alt avg `-0.4022` n `240`; crypto_major avg `-0.3871` n `8`; equity avg `-0.2421` n `212`; fx avg `0.0033` n `6`; index avg `-0.0107` n `27`; metal avg `0.0277` n `21`; unknown avg `0.5348` n `1465`
- 4h: commodity avg `0.3657` n `13`; crypto_alt avg `-0.5588` n `240`; crypto_major avg `0.2812` n `8`; equity avg `-0.1458` n `212`; fx avg `-0.0066` n `6`; index avg `0.0134` n `27`; metal avg `-0.0421` n `21`; unknown avg `41.1501` n `1453`
- 24h: commodity avg `1.2648` n `13`; crypto_alt avg `-3.6391` n `240`; crypto_major avg `-3.0674` n `8`; equity avg `-1.4669` n `212`; fx avg `-0.0346` n `6`; index avg `-0.1916` n `27`; metal avg `-0.1742` n `21`; unknown avg `1.8566` n `1121`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1772`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1485`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1439`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1394`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1363`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1331`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1287`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1185`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1161`, n `668`, weak_sample_signal
