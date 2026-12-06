# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T18:37:29.391252+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0062` n `13`; crypto_alt avg `0.0744` n `240`; crypto_major avg `0.0576` n `8`; equity avg `0.1637` n `169`; fx avg `0.0108` n `6`; index avg `0.0114` n `27`; metal avg `-0.0084` n `21`; unknown avg `0.6929` n `1271`
- 1h: commodity avg `-0.0115` n `13`; crypto_alt avg `0.1478` n `240`; crypto_major avg `-0.1292` n `8`; equity avg `0.2168` n `169`; fx avg `0.0036` n `6`; index avg `0.0194` n `27`; metal avg `0.0031` n `21`; unknown avg `7.9482` n `1249`
- 4h: commodity avg `-0.029` n `13`; crypto_alt avg `-0.0089` n `240`; crypto_major avg `0.0792` n `8`; equity avg `0.327` n `169`; fx avg `0.0172` n `6`; index avg `0.0621` n `27`; metal avg `0.0675` n `21`; unknown avg `358.0789` n `1207`
- 24h: commodity avg `0.105` n `13`; crypto_alt avg `6.3081` n `240`; crypto_major avg `7.25` n `8`; equity avg `1.8057` n `169`; fx avg `0.0595` n `6`; index avg `0.1155` n `27`; metal avg `0.1815` n `21`; unknown avg `29.9728` n `1071`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1401`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1277`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1103`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1069`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1002`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
