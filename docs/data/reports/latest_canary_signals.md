# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T12:07:37.774497+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0747` n `13`; crypto_alt avg `-0.1044` n `240`; crypto_major avg `-0.1059` n `8`; equity avg `-0.0971` n `206`; fx avg `-0.0113` n `6`; index avg `-0.0062` n `27`; metal avg `-0.0157` n `21`; unknown avg `0.0919` n `1364`
- 1h: commodity avg `-0.0744` n `13`; crypto_alt avg `0.1674` n `240`; crypto_major avg `-0.1272` n `8`; equity avg `-0.1879` n `206`; fx avg `-0.0025` n `6`; index avg `-0.0178` n `27`; metal avg `0.0361` n `21`; unknown avg `0.4279` n `1363`
- 4h: commodity avg `-0.0871` n `13`; crypto_alt avg `0.0929` n `240`; crypto_major avg `-0.3671` n `8`; equity avg `-0.5201` n `206`; fx avg `0.0667` n `6`; index avg `-0.0636` n `27`; metal avg `-0.0154` n `21`; unknown avg `5.3883` n `1354`
- 24h: commodity avg `-0.5357` n `13`; crypto_alt avg `0.9656` n `240`; crypto_major avg `-0.155` n `8`; equity avg `1.2325` n `206`; fx avg `-0.0749` n `6`; index avg `0.1303` n `27`; metal avg `0.3657` n `21`; unknown avg `34.154` n `1104`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1307`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.125`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1119`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1018`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.091`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
