# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T17:07:42.666520+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.008` n `13`; crypto_alt avg `-0.2347` n `240`; crypto_major avg `-0.2396` n `8`; equity avg `-0.465` n `188`; fx avg `0.0094` n `6`; index avg `-0.0408` n `27`; metal avg `-0.0285` n `21`; unknown avg `0.1251` n `1348`
- 1h: commodity avg `-0.1131` n `13`; crypto_alt avg `-0.6147` n `240`; crypto_major avg `-0.3465` n `8`; equity avg `-0.4779` n `188`; fx avg `-0.0044` n `6`; index avg `-0.0327` n `27`; metal avg `-0.101` n `21`; unknown avg `0.638` n `1350`
- 4h: commodity avg `-0.1666` n `13`; crypto_alt avg `-0.505` n `240`; crypto_major avg `-0.1288` n `8`; equity avg `-0.5383` n `188`; fx avg `-0.0017` n `6`; index avg `0.0279` n `27`; metal avg `0.1845` n `21`; unknown avg `-0.3045` n `1330`
- 24h: commodity avg `0.8568` n `13`; crypto_alt avg `-1.3324` n `240`; crypto_major avg `-0.8703` n `8`; equity avg `-2.9592` n `188`; fx avg `0.0627` n `6`; index avg `-0.2168` n `27`; metal avg `-0.2842` n `21`; unknown avg `2.668` n `994`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1261`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1228`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1191`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0758`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0752`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0716`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0716`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0674`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0649`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0628`, n `668`, weak_sample_signal
