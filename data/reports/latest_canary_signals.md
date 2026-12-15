# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T09:37:34.985524+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0563` n `13`; crypto_alt avg `0.0709` n `240`; crypto_major avg `0.0888` n `8`; equity avg `-0.0864` n `169`; fx avg `0.008` n `6`; index avg `-0.0127` n `27`; metal avg `0.0156` n `21`; unknown avg `0.1794` n `1278`
- 1h: commodity avg `-0.0914` n `13`; crypto_alt avg `0.9918` n `240`; crypto_major avg `0.7236` n `8`; equity avg `-0.2172` n `169`; fx avg `-0.0045` n `6`; index avg `-0.0315` n `27`; metal avg `-0.0526` n `21`; unknown avg `4.8898` n `1226`
- 4h: commodity avg `-0.2813` n `13`; crypto_alt avg `0.3408` n `240`; crypto_major avg `0.0334` n `8`; equity avg `0.0859` n `169`; fx avg `0.002` n `6`; index avg `0.0079` n `27`; metal avg `0.0574` n `21`; unknown avg `5.3584` n `1171`
- 24h: commodity avg `-0.4796` n `13`; crypto_alt avg `-3.538` n `240`; crypto_major avg `-3.6565` n `8`; equity avg `-1.5441` n `169`; fx avg `0.0533` n `6`; index avg `-0.2052` n `27`; metal avg `-0.0137` n `21`; unknown avg `3.8988` n `1119`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.156`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1383`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1228`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.109`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1063`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1016`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
