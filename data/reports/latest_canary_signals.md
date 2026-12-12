# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T00:07:37.826072+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0194` n `13`; crypto_alt avg `0.1509` n `240`; crypto_major avg `0.3624` n `8`; equity avg `0.0244` n `169`; fx avg `0.0218` n `6`; index avg `0.0105` n `27`; metal avg `0.01` n `21`; unknown avg `0.0953` n `1247`
- 1h: commodity avg `0.0149` n `13`; crypto_alt avg `0.4935` n `240`; crypto_major avg `0.5443` n `8`; equity avg `-0.0989` n `169`; fx avg `0.0197` n `6`; index avg `-0.0148` n `27`; metal avg `-0.0003` n `21`; unknown avg `0.2372` n `1249`
- 4h: commodity avg `-0.0514` n `13`; crypto_alt avg `0.9528` n `240`; crypto_major avg `1.2662` n `8`; equity avg `0.3593` n `169`; fx avg `-0.0263` n `6`; index avg `0.0289` n `27`; metal avg `0.0877` n `21`; unknown avg `0.5701` n `1169`
- 24h: commodity avg `-1.2467` n `13`; crypto_alt avg `1.3108` n `240`; crypto_major avg `0.5134` n `8`; equity avg `1.9276` n `169`; fx avg `-0.0873` n `6`; index avg `0.2192` n `27`; metal avg `0.499` n `21`; unknown avg `5.1177` n `952`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.175`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1171`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1167`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1141`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1108`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0974`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
