# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T10:07:31.975242+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0234` n `13`; crypto_alt avg `0.0132` n `239`; crypto_major avg `0.0629` n `8`; equity avg `-0.2076` n `168`; fx avg `-0.0151` n `6`; index avg `-0.0122` n `27`; metal avg `-0.0033` n `21`; unknown avg `0.1197` n `1251`
- 1h: commodity avg `0.07` n `13`; crypto_alt avg `-0.2042` n `239`; crypto_major avg `-0.0647` n `8`; equity avg `-0.4858` n `168`; fx avg `0.0014` n `6`; index avg `-0.0335` n `27`; metal avg `-0.0672` n `21`; unknown avg `0.1474` n `1251`
- 4h: commodity avg `0.0583` n `13`; crypto_alt avg `-0.3179` n `239`; crypto_major avg `-0.5686` n `8`; equity avg `-0.3563` n `168`; fx avg `0.0341` n `6`; index avg `-0.0083` n `27`; metal avg `-0.2726` n `21`; unknown avg `42.2061` n `1195`
- 24h: commodity avg `0.2163` n `13`; crypto_alt avg `1.9421` n `238`; crypto_major avg `2.6745` n `8`; equity avg `2.2089` n `151`; fx avg `-0.1267` n `6`; index avg `0.3247` n `27`; metal avg `-0.0309` n `20`; unknown avg `8.3663` n `1010`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1425`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1358`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1143`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0775`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0659`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0651`, n `668`, weak_sample_signal
