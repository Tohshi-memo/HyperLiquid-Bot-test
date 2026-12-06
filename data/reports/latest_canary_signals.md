# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T09:07:28.178989+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0044` n `13`; crypto_alt avg `-0.0272` n `240`; crypto_major avg `-0.2166` n `8`; equity avg `-0.0281` n `169`; fx avg `0.0043` n `6`; index avg `-0.0003` n `27`; metal avg `0.0067` n `21`; unknown avg `40.0401` n `1251`
- 1h: commodity avg `-0.0164` n `13`; crypto_alt avg `0.2623` n `240`; crypto_major avg `-0.2459` n `8`; equity avg `-0.0274` n `169`; fx avg `0.0081` n `6`; index avg `-0.0048` n `27`; metal avg `0.0059` n `21`; unknown avg `41.0791` n `1215`
- 4h: commodity avg `-0.0047` n `13`; crypto_alt avg `0.8251` n `240`; crypto_major avg `0.224` n `8`; equity avg `0.0836` n `169`; fx avg `0.0124` n `6`; index avg `-0.0047` n `27`; metal avg `0.0216` n `21`; unknown avg `2.401` n `1191`
- 24h: commodity avg `0.0399` n `13`; crypto_alt avg `0.46` n `240`; crypto_major avg `-0.1271` n `8`; equity avg `-0.1426` n `169`; fx avg `0.067` n `6`; index avg `-0.0964` n `27`; metal avg `0.0078` n `21`; unknown avg `251.835` n `1039`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1393`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1118`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0952`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0719`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0718`, n `668`, weak_sample_signal
