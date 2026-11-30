# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T16:22:37.701700+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1081` n `13`; crypto_alt avg `0.3498` n `239`; crypto_major avg `0.2755` n `8`; equity avg `0.2965` n `168`; fx avg `-0.0076` n `6`; index avg `0.0341` n `27`; metal avg `-0.0124` n `21`; unknown avg `-0.2646` n `1261`
- 1h: commodity avg `-0.0825` n `13`; crypto_alt avg `0.3433` n `239`; crypto_major avg `0.164` n `8`; equity avg `0.4567` n `168`; fx avg `-0.041` n `6`; index avg `0.0223` n `27`; metal avg `-0.0532` n `21`; unknown avg `-0.5105` n `1251`
- 4h: commodity avg `0.019` n `13`; crypto_alt avg `-0.3272` n `239`; crypto_major avg `-0.1555` n `8`; equity avg `1.2244` n `168`; fx avg `-0.1276` n `6`; index avg `0.0607` n `27`; metal avg `-0.2109` n `21`; unknown avg `4.5886` n `1249`
- 24h: commodity avg `0.0481` n `13`; crypto_alt avg `-0.6009` n `239`; crypto_major avg `-0.9019` n `8`; equity avg `1.978` n `168`; fx avg `-0.2827` n `6`; index avg `0.2252` n `27`; metal avg `-0.4045` n `20`; unknown avg `5.8379` n `1023`

## Correlations

- risk_on_score -> commodity_forward_1h_return_pct: corr `0.1196`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1094`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1071`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `0.062`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0538`, n `668`, weak_sample_signal
