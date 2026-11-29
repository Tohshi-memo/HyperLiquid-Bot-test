# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T11:37:28.310320+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0023` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0061` n `13`; crypto_alt avg `0.2181` n `239`; crypto_major avg `0.3535` n `8`; equity avg `0.1448` n `168`; fx avg `-0.0041` n `6`; index avg `0.013` n `27`; metal avg `0.0088` n `20`; unknown avg `71.1917` n `1266`
- 1h: commodity avg `0.0421` n `13`; crypto_alt avg `0.3616` n `239`; crypto_major avg `0.8819` n `8`; equity avg `0.2884` n `168`; fx avg `-0.0014` n `6`; index avg `0.0251` n `27`; metal avg `0.0312` n `20`; unknown avg `2.0577` n `1258`
- 4h: commodity avg `-0.0075` n `13`; crypto_alt avg `-1.0515` n `239`; crypto_major avg `-1.0507` n `8`; equity avg `-0.4658` n `168`; fx avg `0.0021` n `6`; index avg `-0.0484` n `27`; metal avg `-0.0911` n `20`; unknown avg `228.607` n `1154`
- 24h: commodity avg `0.1165` n `13`; crypto_alt avg `-2.7584` n `239`; crypto_major avg `-0.8645` n `8`; equity avg `0.2757` n `168`; fx avg `-0.003` n `6`; index avg `0.0544` n `27`; metal avg `-0.0746` n `20`; unknown avg `47.7839` n `1075`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1437`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1004`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0582`, n `668`, weak_sample_signal
