# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T04:22:33.097686+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0027` n `13`; crypto_alt avg `-0.1426` n `240`; crypto_major avg `-0.0148` n `8`; equity avg `-0.2004` n `169`; fx avg `-0.009` n `6`; index avg `-0.0378` n `27`; metal avg `-0.0549` n `21`; unknown avg `-0.0684` n `1260`
- 1h: commodity avg `0.0436` n `13`; crypto_alt avg `-0.3242` n `240`; crypto_major avg `-0.1029` n `8`; equity avg `-0.4492` n `169`; fx avg `-0.03` n `6`; index avg `-0.0484` n `27`; metal avg `-0.1439` n `21`; unknown avg `35.8511` n `1242`
- 4h: commodity avg `0.3236` n `13`; crypto_alt avg `0.1642` n `240`; crypto_major avg `0.3262` n `8`; equity avg `-1.1737` n `169`; fx avg `-0.0365` n `6`; index avg `-0.1293` n `27`; metal avg `-0.398` n `21`; unknown avg `4.0253` n `1229`
- 24h: commodity avg `0.2024` n `13`; crypto_alt avg `3.8776` n `240`; crypto_major avg `4.1246` n `8`; equity avg `-0.2168` n `169`; fx avg `-0.0846` n `6`; index avg `0.0058` n `27`; metal avg `0.0281` n `21`; unknown avg `305.0871` n `1019`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.155`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1232`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1186`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1164`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0989`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0848`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
