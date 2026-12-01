# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T04:37:28.411891+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.5797` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0261` n `13`; crypto_alt avg `0.1551` n `239`; crypto_major avg `0.2447` n `8`; equity avg `0.2395` n `168`; fx avg `-0.0085` n `6`; index avg `0.0365` n `27`; metal avg `0.0728` n `21`; unknown avg `2.4279` n `1265`
- 1h: commodity avg `-0.0358` n `13`; crypto_alt avg `-0.1073` n `239`; crypto_major avg `-0.0223` n `8`; equity avg `-0.0471` n `168`; fx avg `0.0107` n `6`; index avg `-0.0104` n `27`; metal avg `0.1255` n `21`; unknown avg `1.0515` n `1249`
- 4h: commodity avg `0.2589` n `13`; crypto_alt avg `1.8619` n `239`; crypto_major avg `1.8075` n `8`; equity avg `0.7013` n `168`; fx avg `0.0215` n `6`; index avg `0.1189` n `27`; metal avg `0.2278` n `21`; unknown avg `2.9959` n `1235`
- 24h: commodity avg `-0.3257` n `13`; crypto_alt avg `2.5575` n `239`; crypto_major avg `1.7637` n `8`; equity avg `2.1615` n `168`; fx avg `-0.1404` n `6`; index avg `0.233` n `27`; metal avg `-0.4494` n `21`; unknown avg `101.7532` n `1045`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1021`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0541`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0528`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0484`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0452`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0428`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0423`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0418`, n `668`, weak_sample_signal
