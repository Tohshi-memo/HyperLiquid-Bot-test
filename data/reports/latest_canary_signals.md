# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T01:37:23.207378+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.056` n `13`; crypto_alt avg `-0.5802` n `239`; crypto_major avg `-0.8803` n `8`; equity avg `-0.8906` n `168`; fx avg `0.0337` n `6`; index avg `-0.0625` n `27`; metal avg `-0.1153` n `21`; unknown avg `42.6746` n `1263`
- 1h: commodity avg `0.0084` n `13`; crypto_alt avg `-0.2191` n `239`; crypto_major avg `-0.6595` n `8`; equity avg `-0.468` n `168`; fx avg `0.0187` n `6`; index avg `-0.0166` n `27`; metal avg `0.0106` n `21`; unknown avg `6.6184` n `1259`
- 4h: commodity avg `-0.1117` n `13`; crypto_alt avg `0.4286` n `239`; crypto_major avg `0.5` n `8`; equity avg `0.1537` n `168`; fx avg `0.0442` n `6`; index avg `0.0577` n `27`; metal avg `0.13` n `21`; unknown avg `597.2777` n `1161`
- 24h: commodity avg `-0.1842` n `13`; crypto_alt avg `0.2571` n `239`; crypto_major avg `0.9031` n `8`; equity avg `1.2447` n `168`; fx avg `0.0666` n `6`; index avg `0.1906` n `27`; metal avg `0.0987` n `20`; unknown avg `234.597` n `982`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1533`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1524`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1296`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1247`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0687`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0548`, n `668`, weak_sample_signal
