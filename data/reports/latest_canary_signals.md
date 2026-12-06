# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T14:22:26.906823+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0046` n `13`; crypto_alt avg `-0.2715` n `240`; crypto_major avg `-0.0163` n `8`; equity avg `0.3065` n `169`; fx avg `0.0` n `6`; index avg `0.0208` n `27`; metal avg `0.0103` n `21`; unknown avg `0.0538` n `1269`
- 1h: commodity avg `-0.0227` n `13`; crypto_alt avg `-0.421` n `240`; crypto_major avg `-0.8309` n `8`; equity avg `0.309` n `169`; fx avg `-0.0026` n `6`; index avg `0.032` n `27`; metal avg `0.0021` n `21`; unknown avg `337.1476` n `1257`
- 4h: commodity avg `0.0393` n `13`; crypto_alt avg `1.5656` n `240`; crypto_major avg `1.5005` n `8`; equity avg `0.7386` n `169`; fx avg `-0.0124` n `6`; index avg `0.1005` n `27`; metal avg `0.0314` n `21`; unknown avg `0.0563` n `1243`
- 24h: commodity avg `0.146` n `13`; crypto_alt avg `5.6204` n `240`; crypto_major avg `5.8235` n `8`; equity avg `1.3108` n `169`; fx avg `0.0732` n `6`; index avg `0.0348` n `27`; metal avg `0.0952` n `21`; unknown avg `68.5412` n `1075`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1487`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1243`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.106`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0961`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0707`, n `668`, weak_sample_signal
