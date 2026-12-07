# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T09:22:26.761484+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1315` n `13`; crypto_alt avg `0.02` n `240`; crypto_major avg `-0.0511` n `8`; equity avg `0.3854` n `169`; fx avg `0.0031` n `6`; index avg `0.0475` n `27`; metal avg `0.0397` n `21`; unknown avg `0.2619` n `1270`
- 1h: commodity avg `-0.0949` n `13`; crypto_alt avg `0.4602` n `240`; crypto_major avg `0.6041` n `8`; equity avg `0.4702` n `169`; fx avg `0.0169` n `6`; index avg `0.0593` n `27`; metal avg `0.0688` n `21`; unknown avg `4.5201` n `1162`
- 4h: commodity avg `-0.1957` n `13`; crypto_alt avg `0.7358` n `240`; crypto_major avg `1.0516` n `8`; equity avg `0.6329` n `169`; fx avg `0.0411` n `6`; index avg `0.0963` n `27`; metal avg `0.2306` n `21`; unknown avg `4.8948` n `1054`
- 24h: commodity avg `0.068` n `13`; crypto_alt avg `5.2678` n `240`; crypto_major avg `6.7175` n `8`; equity avg `0.5479` n `169`; fx avg `-0.0784` n `6`; index avg `0.1263` n `27`; metal avg `0.192` n `21`; unknown avg `2.0696` n `961`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.163`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1326`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1278`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1079`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
