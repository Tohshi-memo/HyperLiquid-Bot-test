# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T05:22:23.339190+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0413` n `13`; crypto_alt avg `0.09` n `240`; crypto_major avg `0.0506` n `8`; equity avg `0.1834` n `169`; fx avg `-0.0136` n `6`; index avg `0.0244` n `27`; metal avg `0.0341` n `21`; unknown avg `0.0751` n `1280`
- 1h: commodity avg `-0.037` n `13`; crypto_alt avg `-0.0767` n `240`; crypto_major avg `0.0879` n `8`; equity avg `0.4287` n `169`; fx avg `-0.0103` n `6`; index avg `0.0231` n `27`; metal avg `0.0112` n `21`; unknown avg `7.2375` n `1264`
- 4h: commodity avg `0.0582` n `13`; crypto_alt avg `1.1575` n `240`; crypto_major avg `1.1809` n `8`; equity avg `2.5782` n `169`; fx avg `-0.079` n `6`; index avg `0.2845` n `27`; metal avg `0.1548` n `21`; unknown avg `1.8517` n `1246`
- 24h: commodity avg `-0.2046` n `13`; crypto_alt avg `1.6208` n `240`; crypto_major avg `1.684` n `8`; equity avg `0.8932` n `169`; fx avg `0.0909` n `6`; index avg `-0.0036` n `27`; metal avg `0.0065` n `21`; unknown avg `45.5104` n `1123`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1656`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1607`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.157`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1501`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1376`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1268`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1215`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.121`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1145`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
