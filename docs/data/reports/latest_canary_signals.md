# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T19:37:36.975197+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.1337` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `1.7582` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.5515` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0758` n `13`; crypto_alt avg `-0.0739` n `240`; crypto_major avg `-0.0831` n `8`; equity avg `-0.1341` n `169`; fx avg `0.002` n `6`; index avg `-0.0095` n `27`; metal avg `-0.0062` n `21`; unknown avg `0.3084` n `1278`
- 1h: commodity avg `0.1419` n `13`; crypto_alt avg `0.6138` n `240`; crypto_major avg `0.5579` n `8`; equity avg `-0.0313` n `169`; fx avg `-0.0105` n `6`; index avg `0.0323` n `27`; metal avg `-0.0085` n `21`; unknown avg `-0.0478` n `1264`
- 4h: commodity avg `-0.1737` n `13`; crypto_alt avg `1.2423` n `240`; crypto_major avg `1.96` n `8`; equity avg `0.4085` n `169`; fx avg `0.0428` n `6`; index avg `0.036` n `27`; metal avg `0.2018` n `21`; unknown avg `29.1422` n `1252`
- 24h: commodity avg `-0.4441` n `13`; crypto_alt avg `-1.3195` n `240`; crypto_major avg `-1.0169` n `8`; equity avg `-0.8744` n `169`; fx avg `0.2512` n `6`; index avg `-0.1751` n `27`; metal avg `0.5022` n `21`; unknown avg `32.9458` n `1123`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1524`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1418`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1227`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.113`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0967`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
