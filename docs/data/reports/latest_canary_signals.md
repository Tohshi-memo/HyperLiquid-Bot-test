# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T18:52:29.150769+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0069` n `13`; crypto_alt avg `0.1769` n `239`; crypto_major avg `0.1666` n `8`; equity avg `0.0365` n `168`; fx avg `0.0032` n `6`; index avg `0.0226` n `27`; metal avg `0.0175` n `20`; unknown avg `2.8509` n `1267`
- 1h: commodity avg `0.019` n `13`; crypto_alt avg `0.529` n `239`; crypto_major avg `0.5934` n `8`; equity avg `0.0878` n `168`; fx avg `-0.008` n `6`; index avg `0.032` n `27`; metal avg `0.0229` n `20`; unknown avg `82.252` n `1251`
- 4h: commodity avg `0.0607` n `13`; crypto_alt avg `0.9818` n `239`; crypto_major avg `1.0669` n `8`; equity avg `0.361` n `168`; fx avg `-0.0115` n `6`; index avg `0.048` n `27`; metal avg `0.0193` n `20`; unknown avg `5.737` n `1211`
- 24h: commodity avg `0.0574` n `13`; crypto_alt avg `1.2243` n `239`; crypto_major avg `2.1764` n `8`; equity avg `1.915` n `168`; fx avg `0.0273` n `6`; index avg `0.2483` n `27`; metal avg `0.0843` n `20`; unknown avg `7.0996` n `1036`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1638`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1524`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1344`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1335`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0908`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
