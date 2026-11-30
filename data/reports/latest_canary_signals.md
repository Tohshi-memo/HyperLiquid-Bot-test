# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T00:22:24.369797+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `1.5344` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0075` n `13`; crypto_alt avg `-0.0242` n `239`; crypto_major avg `-0.1671` n `8`; equity avg `0.0892` n `168`; fx avg `0.0126` n `6`; index avg `0.0196` n `27`; metal avg `-0.0494` n `21`; unknown avg `158.1904` n `1265`
- 1h: commodity avg `-0.0374` n `13`; crypto_alt avg `1.2199` n `239`; crypto_major avg `1.4927` n `8`; equity avg `0.7188` n `168`; fx avg `0.02` n `6`; index avg `0.0827` n `27`; metal avg `-0.0417` n `21`; unknown avg `632.3505` n `1221`
- 4h: commodity avg `-0.1153` n `13`; crypto_alt avg `-0.4667` n `239`; crypto_major avg `-0.3296` n `8`; equity avg `-0.2345` n `168`; fx avg `0.0303` n `6`; index avg `0.0068` n `27`; metal avg `0.0605` n `21`; unknown avg `630.3551` n `1143`
- 24h: commodity avg `-0.3598` n `13`; crypto_alt avg `0.3819` n `239`; crypto_major avg `1.2857` n `8`; equity avg `1.6917` n `168`; fx avg `0.0384` n `6`; index avg `0.2055` n `27`; metal avg `0.1557` n `20`; unknown avg `174.9245` n `990`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1507`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1444`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1215`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1202`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0697`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0583`, n `668`, weak_sample_signal
