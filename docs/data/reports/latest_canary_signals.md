# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T09:37:32.074594+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0036` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0468` n `13`; crypto_alt avg `0.0794` n `240`; crypto_major avg `0.0811` n `8`; equity avg `0.1418` n `169`; fx avg `0.0015` n `6`; index avg `0.0138` n `27`; metal avg `-0.0082` n `21`; unknown avg `157.6923` n `1267`
- 1h: commodity avg `-0.1287` n `13`; crypto_alt avg `0.25` n `240`; crypto_major avg `-0.3738` n `8`; equity avg `0.1022` n `169`; fx avg `-0.0197` n `6`; index avg `0.0023` n `27`; metal avg `-0.0251` n `21`; unknown avg `11.774` n `1233`
- 4h: commodity avg `-0.2762` n `13`; crypto_alt avg `-0.424` n `240`; crypto_major avg `-0.9915` n `8`; equity avg `0.2766` n `169`; fx avg `0.0523` n `6`; index avg `0.0121` n `27`; metal avg `-0.0093` n `21`; unknown avg `-0.6432` n `1149`
- 24h: commodity avg `-0.6221` n `13`; crypto_alt avg `-0.3741` n `240`; crypto_major avg `-1.6929` n `8`; equity avg `-1.3934` n `169`; fx avg `0.0016` n `6`; index avg `-0.2519` n `27`; metal avg `-0.6211` n `21`; unknown avg `384.9347` n `968`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0716`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0662`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0655`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0646`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0639`, n `668`, weak_sample_signal
