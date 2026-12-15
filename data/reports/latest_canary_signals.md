# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T19:07:24.297511+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1039` n `13`; crypto_alt avg `0.1515` n `240`; crypto_major avg `0.1872` n `8`; equity avg `0.0044` n `169`; fx avg `-0.0018` n `6`; index avg `0.0046` n `27`; metal avg `-0.0366` n `21`; unknown avg `-0.0149` n `1266`
- 1h: commodity avg `-0.0099` n `13`; crypto_alt avg `-0.3116` n `240`; crypto_major avg `-0.5603` n `8`; equity avg `-1.008` n `169`; fx avg `-0.0125` n `6`; index avg `-0.1121` n `27`; metal avg `-0.1285` n `21`; unknown avg `0.4984` n `1268`
- 4h: commodity avg `-0.2729` n `13`; crypto_alt avg `0.4661` n `240`; crypto_major avg `1.355` n `8`; equity avg `-0.0534` n `169`; fx avg `0.0442` n `6`; index avg `-0.0721` n `27`; metal avg `0.0799` n `21`; unknown avg `28.808` n `1252`
- 24h: commodity avg `-0.6097` n `13`; crypto_alt avg `-2.0261` n `240`; crypto_major avg `-1.436` n `8`; equity avg `-1.1504` n `169`; fx avg `0.2544` n `6`; index avg `-0.2258` n `27`; metal avg `0.4802` n `21`; unknown avg `32.8966` n `1125`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1518`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1415`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1222`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1153`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1054`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1032`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
