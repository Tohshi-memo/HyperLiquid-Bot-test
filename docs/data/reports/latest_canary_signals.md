# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T02:52:28.858548+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0357` n `13`; crypto_alt avg `0.043` n `240`; crypto_major avg `0.0053` n `8`; equity avg `0.0051` n `169`; fx avg `0.0` n `6`; index avg `-0.002` n `27`; metal avg `0.0001` n `21`; unknown avg `-0.0696` n `1274`
- 1h: commodity avg `-0.021` n `13`; crypto_alt avg `0.3798` n `240`; crypto_major avg `0.2797` n `8`; equity avg `0.0913` n `169`; fx avg `0.0021` n `6`; index avg `0.001` n `27`; metal avg `0.0062` n `21`; unknown avg `-0.0107` n `1260`
- 4h: commodity avg `-0.013` n `13`; crypto_alt avg `0.5667` n `240`; crypto_major avg `0.0952` n `8`; equity avg `0.0126` n `169`; fx avg `0.0106` n `6`; index avg `-0.0018` n `27`; metal avg `-0.0185` n `21`; unknown avg `1.7241` n `1240`
- 24h: commodity avg `0.0119` n `13`; crypto_alt avg `0.348` n `240`; crypto_major avg `0.8061` n `8`; equity avg `0.295` n `169`; fx avg `0.0341` n `6`; index avg `-0.0031` n `27`; metal avg `0.0144` n `21`; unknown avg `109.7778` n `1099`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1577`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1148`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.111`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1103`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1087`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1005`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0863`, n `668`, weak_sample_signal
