# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T19:22:35.399865+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.73` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0784` n `13`; crypto_alt avg `0.0093` n `240`; crypto_major avg `0.1691` n `8`; equity avg `0.1038` n `206`; fx avg `0.0086` n `6`; index avg `0.0239` n `27`; metal avg `0.022` n `21`; unknown avg `0.9955` n `1372`
- 1h: commodity avg `-0.0025` n `13`; crypto_alt avg `0.0901` n `240`; crypto_major avg `0.1091` n `8`; equity avg `0.4102` n `206`; fx avg `0.0093` n `6`; index avg `0.0467` n `27`; metal avg `0.0672` n `21`; unknown avg `0.8595` n `1344`
- 4h: commodity avg `0.0078` n `13`; crypto_alt avg `-0.3523` n `240`; crypto_major avg `0.0181` n `8`; equity avg `0.1575` n `206`; fx avg `0.002` n `6`; index avg `0.0377` n `27`; metal avg `0.0358` n `21`; unknown avg `28.6832` n `1300`
- 24h: commodity avg `-0.8975` n `13`; crypto_alt avg `-3.699` n `240`; crypto_major avg `-3.2197` n `8`; equity avg `-1.3325` n `206`; fx avg `0.0637` n `6`; index avg `-0.0426` n `27`; metal avg `-0.5681` n `21`; unknown avg `330.865` n `989`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.134`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1261`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.119`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1156`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1134`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1047`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0978`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
