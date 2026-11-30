# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T04:37:23.865060+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0354` n `13`; crypto_alt avg `0.2544` n `239`; crypto_major avg `0.0868` n `8`; equity avg `-0.0341` n `168`; fx avg `0.0177` n `6`; index avg `-0.0065` n `27`; metal avg `0.0547` n `21`; unknown avg `39.0411` n `1265`
- 1h: commodity avg `0.0217` n `13`; crypto_alt avg `0.1482` n `239`; crypto_major avg `0.0701` n `8`; equity avg `0.3745` n `168`; fx avg `-0.0375` n `6`; index avg `0.0385` n `27`; metal avg `0.0556` n `21`; unknown avg `1.0381` n `1257`
- 4h: commodity avg `0.3318` n `13`; crypto_alt avg `0.481` n `239`; crypto_major avg `0.7182` n `8`; equity avg `0.6403` n `168`; fx avg `-0.1339` n `6`; index avg `0.1011` n `27`; metal avg `0.0929` n `21`; unknown avg `5.3517` n `1239`
- 24h: commodity avg `0.1468` n `13`; crypto_alt avg `1.0153` n `239`; crypto_major avg `2.3456` n `8`; equity avg `2.0331` n `168`; fx avg `-0.0911` n `6`; index avg `0.2731` n `27`; metal avg `0.159` n `20`; unknown avg `185.3146` n `970`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1481`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1406`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1183`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0692`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
