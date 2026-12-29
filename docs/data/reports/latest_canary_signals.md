# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T01:22:37.189478+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.62` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0461` n `13`; crypto_alt avg `0.0633` n `240`; crypto_major avg `0.1636` n `8`; equity avg `0.0288` n `206`; fx avg `-0.018` n `6`; index avg `-0.0026` n `27`; metal avg `-0.0324` n `21`; unknown avg `0.9796` n `1402`
- 1h: commodity avg `0.1108` n `13`; crypto_alt avg `0.3216` n `240`; crypto_major avg `0.1631` n `8`; equity avg `-0.0457` n `206`; fx avg `-0.0269` n `6`; index avg `-0.0184` n `27`; metal avg `0.113` n `21`; unknown avg `0.122` n `1374`
- 4h: commodity avg `0.0426` n `13`; crypto_alt avg `0.9482` n `240`; crypto_major avg `0.5914` n `8`; equity avg `0.136` n `206`; fx avg `-0.0517` n `6`; index avg `-0.0107` n `27`; metal avg `0.1943` n `21`; unknown avg `-0.1097` n `1320`
- 24h: commodity avg `-0.2603` n `13`; crypto_alt avg `-0.5029` n `240`; crypto_major avg `-0.3274` n `8`; equity avg `-0.0728` n `206`; fx avg `-0.0264` n `6`; index avg `0.0495` n `27`; metal avg `-0.0315` n `21`; unknown avg `7.743` n `935`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1225`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1153`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1017`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1005`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1005`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0839`, n `668`, weak_sample_signal
