# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T20:07:32.184433+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.16` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `2.1414` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.1382` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `-0.0203` n `13`; crypto_alt avg `0.1707` n `240`; crypto_major avg `0.2461` n `8`; equity avg `0.1575` n `169`; fx avg `0.001` n `6`; index avg `0.0264` n `27`; metal avg `-0.0143` n `21`; unknown avg `42.5813` n `1245`
- 1h: commodity avg `-0.0213` n `13`; crypto_alt avg `-0.0633` n `240`; crypto_major avg `0.0596` n `8`; equity avg `0.0338` n `169`; fx avg `0.0092` n `6`; index avg `0.0168` n `27`; metal avg `-0.0026` n `21`; unknown avg `1.2236` n `1243`
- 4h: commodity avg `0.0349` n `13`; crypto_alt avg `0.5731` n `240`; crypto_major avg `2.1731` n `8`; equity avg `1.1135` n `169`; fx avg `0.0047` n `6`; index avg `0.1238` n `27`; metal avg `0.0317` n `21`; unknown avg `1.9448` n `1250`
- 24h: commodity avg `0.1953` n `13`; crypto_alt avg `0.8677` n `240`; crypto_major avg `0.2399` n `8`; equity avg `5.0621` n `169`; fx avg `0.1319` n `6`; index avg `0.1753` n `27`; metal avg `-0.1471` n `21`; unknown avg `10.1118` n `1132`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1354`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1298`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0992`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
