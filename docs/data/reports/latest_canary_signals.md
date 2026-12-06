# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T14:37:27.601534+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.4269` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.4263` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `-0.0027` n `13`; crypto_alt avg `0.5436` n `240`; crypto_major avg `0.7853` n `8`; equity avg `0.3665` n `169`; fx avg `-0.0008` n `6`; index avg `0.047` n `27`; metal avg `0.0043` n `21`; unknown avg `0.3883` n `1271`
- 1h: commodity avg `-0.0193` n `13`; crypto_alt avg `0.7203` n `240`; crypto_major avg `1.0463` n `8`; equity avg `0.7877` n `169`; fx avg `-0.0026` n `6`; index avg `0.0777` n `27`; metal avg `0.0182` n `21`; unknown avg `508.1691` n `1261`
- 4h: commodity avg `0.0455` n `13`; crypto_alt avg `2.2124` n `240`; crypto_major avg `2.4718` n `8`; equity avg `1.0793` n `169`; fx avg `0.0011` n `6`; index avg `0.1428` n `27`; metal avg `0.0449` n `21`; unknown avg `0.1554` n `1243`
- 24h: commodity avg `0.1296` n `13`; crypto_alt avg `6.44` n `240`; crypto_major avg `7.2352` n `8`; equity avg `1.6509` n `169`; fx avg `0.0719` n `6`; index avg `0.0775` n `27`; metal avg `0.1051` n `21`; unknown avg `68.9025` n `1075`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1496`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1253`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1063`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.099`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0984`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0698`, n `668`, weak_sample_signal
