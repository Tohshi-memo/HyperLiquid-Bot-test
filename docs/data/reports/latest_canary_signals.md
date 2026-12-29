# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T09:52:35.274738+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0229` n `13`; crypto_alt avg `0.0351` n `240`; crypto_major avg `-0.0321` n `8`; equity avg `-0.1508` n `206`; fx avg `-0.0176` n `6`; index avg `-0.0104` n `27`; metal avg `-0.0353` n `21`; unknown avg `0.0041` n `1409`
- 1h: commodity avg `0.016` n `13`; crypto_alt avg `0.0004` n `240`; crypto_major avg `-0.0774` n `8`; equity avg `-0.4183` n `206`; fx avg `-0.0012` n `6`; index avg `-0.0472` n `27`; metal avg `-0.0588` n `21`; unknown avg `0.3048` n `1373`
- 4h: commodity avg `0.0564` n `13`; crypto_alt avg `-0.0939` n `240`; crypto_major avg `-0.7953` n `8`; equity avg `-0.337` n `206`; fx avg `0.0095` n `6`; index avg `-0.0391` n `27`; metal avg `0.2129` n `21`; unknown avg `1.4325` n `1312`
- 24h: commodity avg `-0.3651` n `13`; crypto_alt avg `1.6238` n `240`; crypto_major avg `0.5632` n `8`; equity avg `1.5443` n `206`; fx avg `-0.1378` n `6`; index avg `0.1175` n `27`; metal avg `0.51` n `21`; unknown avg `6.0266` n `1038`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1318`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1178`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1051`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
