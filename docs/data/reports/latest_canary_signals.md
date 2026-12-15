# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T03:37:40.601682+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0241` n `13`; crypto_alt avg `-0.0332` n `240`; crypto_major avg `-0.1953` n `8`; equity avg `-0.0874` n `169`; fx avg `0.0256` n `6`; index avg `-0.0177` n `27`; metal avg `-0.0453` n `21`; unknown avg `2.1534` n `1275`
- 1h: commodity avg `-0.0085` n `13`; crypto_alt avg `0.165` n `240`; crypto_major avg `-0.3699` n `8`; equity avg `0.0592` n `169`; fx avg `0.0651` n `6`; index avg `0.0012` n `27`; metal avg `0.1257` n `21`; unknown avg `1.0724` n `1263`
- 4h: commodity avg `-0.0985` n `13`; crypto_alt avg `-0.3724` n `240`; crypto_major avg `-0.4977` n `8`; equity avg `-0.1344` n `169`; fx avg `0.1552` n `6`; index avg `-0.1267` n `27`; metal avg `0.2788` n `21`; unknown avg `0.1348` n `1247`
- 24h: commodity avg `-0.467` n `13`; crypto_alt avg `-3.8712` n `240`; crypto_major avg `-3.4878` n `8`; equity avg `-1.5518` n `169`; fx avg `0.0942` n `6`; index avg `-0.2287` n `27`; metal avg `-0.3526` n `21`; unknown avg `254.165` n `983`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.161`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1421`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.121`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1194`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1071`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1063`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
