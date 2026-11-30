# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T03:52:27.369639+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0151` n `13`; crypto_alt avg `0.0922` n `239`; crypto_major avg `0.4107` n `8`; equity avg `0.1802` n `168`; fx avg `-0.0145` n `6`; index avg `0.0137` n `27`; metal avg `-0.0117` n `21`; unknown avg `0.5715` n `1265`
- 1h: commodity avg `0.159` n `13`; crypto_alt avg `-0.176` n `239`; crypto_major avg `0.3963` n `8`; equity avg `0.6259` n `168`; fx avg `-0.0262` n `6`; index avg `0.0629` n `27`; metal avg `0.0349` n `21`; unknown avg `41.1129` n `1257`
- 4h: commodity avg `0.3409` n `13`; crypto_alt avg `0.3481` n `239`; crypto_major avg `1.1324` n `8`; equity avg `0.7351` n `168`; fx avg `-0.0851` n `6`; index avg `0.1192` n `27`; metal avg `-0.0294` n `21`; unknown avg `537.5587` n `1233`
- 24h: commodity avg `0.1417` n `13`; crypto_alt avg `0.8412` n `239`; crypto_major avg `2.4921` n `8`; equity avg `1.7646` n `168`; fx avg `-0.0731` n `6`; index avg `0.2415` n `27`; metal avg `0.0894` n `20`; unknown avg `266.7949` n `972`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1483`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.141`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1181`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0878`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
