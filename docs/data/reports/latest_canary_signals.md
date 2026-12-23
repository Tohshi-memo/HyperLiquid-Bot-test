# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T17:37:33.582102+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0307` n `13`; crypto_alt avg `0.0921` n `240`; crypto_major avg `0.0784` n `8`; equity avg `0.1692` n `196`; fx avg `-0.0105` n `6`; index avg `0.0065` n `27`; metal avg `-0.0186` n `21`; unknown avg `0.8996` n `1364`
- 1h: commodity avg `-0.0693` n `13`; crypto_alt avg `0.1137` n `240`; crypto_major avg `0.1717` n `8`; equity avg `-0.0034` n `196`; fx avg `-0.0379` n `6`; index avg `0.0123` n `27`; metal avg `0.125` n `21`; unknown avg `1.0889` n `1348`
- 4h: commodity avg `-0.1499` n `13`; crypto_alt avg `-0.0024` n `240`; crypto_major avg `0.2849` n `8`; equity avg `0.7758` n `196`; fx avg `-0.0375` n `6`; index avg `0.0611` n `27`; metal avg `0.2111` n `21`; unknown avg `0.7743` n `1330`
- 24h: commodity avg `-0.8473` n `13`; crypto_alt avg `2.7546` n `240`; crypto_major avg `3.1761` n `8`; equity avg `1.4288` n `194`; fx avg `-0.0806` n `6`; index avg `0.1695` n `27`; metal avg `0.3576` n `21`; unknown avg `5.734` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1453`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1128`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.089`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0705`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0627`, n `668`, weak_sample_signal
