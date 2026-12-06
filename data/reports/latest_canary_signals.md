# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T14:52:29.017824+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.5811` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0069` n `13`; crypto_alt avg `-0.3716` n `240`; crypto_major avg `-0.515` n `8`; equity avg `0.1408` n `169`; fx avg `-0.0005` n `6`; index avg `0.0135` n `27`; metal avg `0.0191` n `21`; unknown avg `4.7511` n `1271`
- 1h: commodity avg `-0.0339` n `13`; crypto_alt avg `0.1013` n `240`; crypto_major avg `0.4218` n `8`; equity avg `0.9464` n `169`; fx avg `-0.0013` n `6`; index avg `0.0917` n `27`; metal avg `0.034` n `21`; unknown avg `318.8253` n `1257`
- 4h: commodity avg `0.0419` n `13`; crypto_alt avg `1.5183` n `240`; crypto_major avg `1.635` n `8`; equity avg `1.1165` n `169`; fx avg `-0.0048` n `6`; index avg `0.1466` n `27`; metal avg `0.0539` n `21`; unknown avg `21.0293` n `1245`
- 24h: commodity avg `0.1033` n `13`; crypto_alt avg `6.8744` n `240`; crypto_major avg `7.3871` n `8`; equity avg `1.9519` n `169`; fx avg `0.0682` n `6`; index avg `0.1046` n `27`; metal avg `0.1133` n `21`; unknown avg `69.5369` n `1075`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1496`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1255`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1065`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0897`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0698`, n `668`, weak_sample_signal
