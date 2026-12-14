# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T13:37:42.934794+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0409` n `13`; crypto_alt avg `0.1462` n `240`; crypto_major avg `0.3082` n `8`; equity avg `0.1567` n `169`; fx avg `-0.0113` n `6`; index avg `0.0161` n `27`; metal avg `0.103` n `21`; unknown avg `0.0894` n `1277`
- 1h: commodity avg `-0.1088` n `13`; crypto_alt avg `0.3066` n `240`; crypto_major avg `0.3673` n `8`; equity avg `-0.0212` n `169`; fx avg `-0.0182` n `6`; index avg `0.0133` n `27`; metal avg `0.0549` n `21`; unknown avg `0.0253` n `1265`
- 4h: commodity avg `-0.1585` n `13`; crypto_alt avg `0.0748` n `240`; crypto_major avg `0.5026` n `8`; equity avg `-0.4` n `169`; fx avg `-0.0551` n `6`; index avg `-0.0297` n `27`; metal avg `0.2108` n `21`; unknown avg `-0.0128` n `1253`
- 24h: commodity avg `-0.0432` n `13`; crypto_alt avg `-0.4606` n `240`; crypto_major avg `-0.5399` n `8`; equity avg `-0.9982` n `169`; fx avg `-0.0504` n `6`; index avg `-0.0708` n `27`; metal avg `-0.3507` n `21`; unknown avg `0.7342` n `1017`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1591`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1178`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1066`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1065`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1004`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
