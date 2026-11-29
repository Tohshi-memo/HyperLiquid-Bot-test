# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T22:07:28.828701+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2594` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0012` n `13`; crypto_alt avg `0.0244` n `239`; crypto_major avg `0.093` n `8`; equity avg `-0.139` n `168`; fx avg `0.0318` n `6`; index avg `-0.0079` n `27`; metal avg `-0.0039` n `21`; unknown avg `42.2386` n `1243`
- 1h: commodity avg `-0.0172` n `13`; crypto_alt avg `-0.8831` n `239`; crypto_major avg `-0.8546` n `8`; equity avg `-0.4253` n `168`; fx avg `0.0428` n `6`; index avg `-0.0322` n `27`; metal avg `-0.0973` n `21`; unknown avg `2.2488` n `1235`
- 4h: commodity avg `-0.0104` n `13`; crypto_alt avg `-1.243` n `239`; crypto_major avg `-1.2985` n `8`; equity avg `-0.4774` n `168`; fx avg `0.0294` n `6`; index avg `-0.0391` n `27`; metal avg `-0.0974` n `20`; unknown avg `2.4289` n `1183`
- 24h: commodity avg `-0.1367` n `13`; crypto_alt avg `-0.2261` n `239`; crypto_major avg `0.4325` n `8`; equity avg `1.1746` n `168`; fx avg `0.057` n `6`; index avg `0.1472` n `27`; metal avg `-0.058` n `20`; unknown avg `124.0737` n `1024`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1538`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1486`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1259`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1238`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.067`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
