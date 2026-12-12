# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T04:22:40.928368+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0024` n `13`; crypto_alt avg `-0.2061` n `240`; crypto_major avg `-0.1511` n `8`; equity avg `-0.1048` n `169`; fx avg `-0.0017` n `6`; index avg `-0.0015` n `27`; metal avg `-0.0113` n `21`; unknown avg `0.6067` n `1267`
- 1h: commodity avg `-0.0111` n `13`; crypto_alt avg `0.2726` n `240`; crypto_major avg `0.1884` n `8`; equity avg `-0.0562` n `169`; fx avg `-0.0016` n `6`; index avg `-0.012` n `27`; metal avg `0.0037` n `21`; unknown avg `2.2947` n `1243`
- 4h: commodity avg `-0.0979` n `13`; crypto_alt avg `-0.0118` n `240`; crypto_major avg `0.0793` n `8`; equity avg `0.1491` n `169`; fx avg `0.0006` n `6`; index avg `0.0017` n `27`; metal avg `0.0132` n `21`; unknown avg `0.1267` n `1243`
- 24h: commodity avg `-1.1098` n `13`; crypto_alt avg `0.6715` n `240`; crypto_major avg `0.121` n `8`; equity avg `1.8554` n `169`; fx avg `-0.085` n `6`; index avg `0.2378` n `27`; metal avg `0.6916` n `21`; unknown avg `479.3688` n `950`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1717`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1162`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1091`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.107`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0942`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0925`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
