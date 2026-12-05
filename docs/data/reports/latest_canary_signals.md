# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T10:37:28.207485+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.001` n `13`; crypto_alt avg `-0.0172` n `240`; crypto_major avg `-0.2496` n `8`; equity avg `-0.0462` n `169`; fx avg `0.0011` n `6`; index avg `-0.0103` n `27`; metal avg `0.0077` n `21`; unknown avg `3.3732` n `1261`
- 1h: commodity avg `0.0142` n `13`; crypto_alt avg `0.0262` n `240`; crypto_major avg `0.3912` n `8`; equity avg `-0.0752` n `169`; fx avg `-0.0044` n `6`; index avg `-0.0169` n `27`; metal avg `0.0211` n `21`; unknown avg `4.1179` n `1247`
- 4h: commodity avg `0.0509` n `13`; crypto_alt avg `-0.2854` n `240`; crypto_major avg `-0.1378` n `8`; equity avg `-0.2003` n `169`; fx avg `-0.0243` n `6`; index avg `-0.0207` n `27`; metal avg `0.01` n `21`; unknown avg `4.4095` n `1209`
- 24h: commodity avg `-0.3345` n `13`; crypto_alt avg `-10.8898` n `240`; crypto_major avg `-10.618` n `8`; equity avg `-1.8188` n `169`; fx avg `0.0174` n `6`; index avg `-0.1851` n `27`; metal avg `1.0378` n `21`; unknown avg `2.0966` n `1065`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1088`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
