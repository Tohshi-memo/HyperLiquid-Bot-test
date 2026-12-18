# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T10:52:30.731129+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0073` n `13`; crypto_alt avg `0.1745` n `240`; crypto_major avg `0.4765` n `8`; equity avg `-0.1377` n `170`; fx avg `0.0023` n `6`; index avg `-0.0135` n `27`; metal avg `0.0186` n `21`; unknown avg `1.793` n `1281`
- 1h: commodity avg `0.0465` n `13`; crypto_alt avg `0.3203` n `240`; crypto_major avg `0.389` n `8`; equity avg `-0.0694` n `170`; fx avg `0.0295` n `6`; index avg `-0.0099` n `27`; metal avg `0.0207` n `21`; unknown avg `0.5105` n `1263`
- 4h: commodity avg `-0.2397` n `13`; crypto_alt avg `-0.2088` n `240`; crypto_major avg `-0.1097` n `8`; equity avg `0.7889` n `170`; fx avg `0.0785` n `6`; index avg `0.1002` n `27`; metal avg `-0.2141` n `21`; unknown avg `-0.1818` n `1167`
- 24h: commodity avg `-0.2735` n `13`; crypto_alt avg `0.6612` n `240`; crypto_major avg `-0.9142` n `8`; equity avg `0.8992` n `170`; fx avg `0.03` n `6`; index avg `0.1578` n `27`; metal avg `-0.2061` n `21`; unknown avg `280.0505` n `1112`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1276`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1212`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0965`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0759`, n `668`, weak_sample_signal
