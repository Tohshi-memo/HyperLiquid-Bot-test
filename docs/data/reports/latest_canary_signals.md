# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T17:37:29.017093+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0065` n `13`; crypto_alt avg `0.1349` n `240`; crypto_major avg `0.1645` n `8`; equity avg `0.03` n `169`; fx avg `0.0089` n `6`; index avg `-0.0002` n `27`; metal avg `0.0031` n `21`; unknown avg `0.6601` n `1277`
- 1h: commodity avg `-0.0001` n `13`; crypto_alt avg `0.1898` n `240`; crypto_major avg `0.3273` n `8`; equity avg `0.0894` n `169`; fx avg `0.0098` n `6`; index avg `-0.0383` n `27`; metal avg `0.0074` n `21`; unknown avg `0.9368` n `1233`
- 4h: commodity avg `0.0166` n `13`; crypto_alt avg `-0.3154` n `240`; crypto_major avg `0.0119` n `8`; equity avg `-0.0715` n `169`; fx avg `-0.0096` n `6`; index avg `-0.0205` n `27`; metal avg `-0.0108` n `21`; unknown avg `0.4825` n `1207`
- 24h: commodity avg `0.0284` n `13`; crypto_alt avg `0.0211` n `240`; crypto_major avg `0.5533` n `8`; equity avg `0.1378` n `169`; fx avg `0.0124` n `6`; index avg `0.0129` n `27`; metal avg `0.0306` n `21`; unknown avg `3.3588` n `1060`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1515`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.147`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1381`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1149`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.1023`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.1017`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
