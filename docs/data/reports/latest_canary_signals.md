# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T09:37:35.149997+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0509` n `13`; crypto_alt avg `-0.0188` n `240`; crypto_major avg `-0.0737` n `8`; equity avg `-0.0562` n `206`; fx avg `-0.0016` n `6`; index avg `-0.0052` n `27`; metal avg `-0.0237` n `21`; unknown avg `0.2767` n `1409`
- 1h: commodity avg `0.0861` n `13`; crypto_alt avg `0.1625` n `240`; crypto_major avg `0.0233` n `8`; equity avg `-0.2918` n `206`; fx avg `0.0287` n `6`; index avg `-0.0488` n `27`; metal avg `0.0036` n `21`; unknown avg `12.4744` n `1375`
- 4h: commodity avg `0.0503` n `13`; crypto_alt avg `-0.258` n `240`; crypto_major avg `-0.9598` n `8`; equity avg `-0.2468` n `206`; fx avg `0.0456` n `6`; index avg `-0.032` n `27`; metal avg `0.3072` n `21`; unknown avg `2.1515` n `1298`
- 24h: commodity avg `-0.3135` n `13`; crypto_alt avg `1.5735` n `240`; crypto_major avg `0.6436` n `8`; equity avg `1.7577` n `206`; fx avg `-0.1271` n `6`; index avg `0.1303` n `27`; metal avg `0.5651` n `21`; unknown avg `3.1927` n `1038`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1322`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1178`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1141`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1057`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
