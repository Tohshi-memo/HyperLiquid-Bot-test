# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T17:22:25.591607+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2203` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0201` n `13`; crypto_alt avg `0.1297` n `240`; crypto_major avg `0.2728` n `8`; equity avg `0.0198` n `169`; fx avg `-0.0054` n `6`; index avg `0.0025` n `27`; metal avg `0.047` n `21`; unknown avg `0.8429` n `1270`
- 1h: commodity avg `0.0051` n `13`; crypto_alt avg `-0.125` n `240`; crypto_major avg `0.1851` n `8`; equity avg `0.4029` n `169`; fx avg `-0.0087` n `6`; index avg `0.0206` n `27`; metal avg `-0.0057` n `21`; unknown avg `40.172` n `1258`
- 4h: commodity avg `-0.113` n `13`; crypto_alt avg `-1.2199` n `240`; crypto_major avg `-1.3234` n `8`; equity avg `-1.2458` n `169`; fx avg `0.0816` n `6`; index avg `-0.1031` n `27`; metal avg `0.0189` n `21`; unknown avg `-0.1644` n `1240`
- 24h: commodity avg `-0.144` n `13`; crypto_alt avg `0.9325` n `240`; crypto_major avg `-1.2212` n `8`; equity avg `3.7778` n `169`; fx avg `0.131` n `6`; index avg `0.0673` n `27`; metal avg `-0.0242` n `21`; unknown avg `10.3802` n `1130`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1406`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1258`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1008`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
