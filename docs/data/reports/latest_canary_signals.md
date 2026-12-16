# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T10:37:33.049702+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0021` n `13`; crypto_alt avg `-0.109` n `240`; crypto_major avg `-0.1697` n `8`; equity avg `-0.2215` n `169`; fx avg `0.0019` n `6`; index avg `-0.0299` n `27`; metal avg `-0.0225` n `21`; unknown avg `-0.1013` n `1280`
- 1h: commodity avg `0.1109` n `13`; crypto_alt avg `0.2953` n `240`; crypto_major avg `-0.1053` n `8`; equity avg `-0.3991` n `169`; fx avg `-0.0068` n `6`; index avg `-0.0578` n `27`; metal avg `-0.0565` n `21`; unknown avg `-0.1885` n `1264`
- 4h: commodity avg `0.0005` n `13`; crypto_alt avg `-0.3862` n `240`; crypto_major avg `-0.8859` n `8`; equity avg `-0.2929` n `169`; fx avg `0.0153` n `6`; index avg `-0.0303` n `27`; metal avg `-0.3052` n `21`; unknown avg `-0.0374` n `1204`
- 24h: commodity avg `0.1819` n `13`; crypto_alt avg `0.3419` n `240`; crypto_major avg `-0.5449` n `8`; equity avg `0.403` n `169`; fx avg `0.128` n `6`; index avg `-0.0671` n `27`; metal avg `-0.4312` n `21`; unknown avg `43.9727` n `1148`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1861`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1602`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1598`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1387`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1365`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.121`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1099`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.102`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0723`, n `668`, weak_sample_signal
