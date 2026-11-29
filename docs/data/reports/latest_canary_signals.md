# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T19:22:26.889802+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0178` n `13`; crypto_alt avg `-0.1452` n `239`; crypto_major avg `-0.2511` n `8`; equity avg `0.0075` n `168`; fx avg `0.0032` n `6`; index avg `0.0127` n `27`; metal avg `0.0182` n `21`; unknown avg `12.3717` n `1265`
- 1h: commodity avg `0.0523` n `13`; crypto_alt avg `-0.0432` n `239`; crypto_major avg `-0.0901` n `8`; equity avg `0.0398` n `168`; fx avg `-0.0207` n `6`; index avg `-0.0073` n `27`; metal avg `0.0147` n `20`; unknown avg `190.2931` n `1261`
- 4h: commodity avg `0.109` n `13`; crypto_alt avg `0.5932` n `239`; crypto_major avg `0.544` n `8`; equity avg `0.4378` n `168`; fx avg `-0.0193` n `6`; index avg `0.0512` n `27`; metal avg `0.0472` n `20`; unknown avg `29.2258` n `1217`
- 24h: commodity avg `0.0689` n `13`; crypto_alt avg `1.1644` n `239`; crypto_major avg `2.0887` n `8`; equity avg `1.9433` n `168`; fx avg `0.0014` n `6`; index avg `0.2078` n `27`; metal avg `0.1072` n `20`; unknown avg `9.798` n `1036`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1647`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1555`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1374`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1356`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0922`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0637`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
