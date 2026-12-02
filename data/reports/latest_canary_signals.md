# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T02:37:29.365370+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0013` n `13`; crypto_alt avg `-0.0113` n `240`; crypto_major avg `-0.0224` n `8`; equity avg `-0.339` n `168`; fx avg `-0.0075` n `6`; index avg `-0.0389` n `27`; metal avg `-0.0401` n `21`; unknown avg `0.1443` n `1264`
- 1h: commodity avg `0.0136` n `13`; crypto_alt avg `0.1382` n `240`; crypto_major avg `0.083` n `8`; equity avg `-0.5803` n `168`; fx avg `-0.019` n `6`; index avg `-0.0505` n `27`; metal avg `-0.1169` n `21`; unknown avg `4.4704` n `1262`
- 4h: commodity avg `0.1053` n `13`; crypto_alt avg `-0.3131` n `240`; crypto_major avg `-0.0518` n `8`; equity avg `-0.3208` n `168`; fx avg `-0.0476` n `6`; index avg `0.0236` n `27`; metal avg `-0.2842` n `21`; unknown avg `97.4883` n `1230`
- 24h: commodity avg `1.2606` n `13`; crypto_alt avg `-1.482` n `240`; crypto_major avg `-1.3389` n `8`; equity avg `0.2213` n `168`; fx avg `0.0308` n `6`; index avg `0.0595` n `27`; metal avg `-0.2462` n `21`; unknown avg `1.6906` n `1104`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0717`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.067`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.065`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0537`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `0.0518`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0465`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.045`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.045`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0445`, n `668`, weak_sample_signal
