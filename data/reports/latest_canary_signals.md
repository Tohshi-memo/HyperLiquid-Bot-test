# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T06:22:26.889006+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0598` n `13`; crypto_alt avg `-0.1053` n `239`; crypto_major avg `-0.096` n `8`; equity avg `0.1298` n `168`; fx avg `0.0201` n `6`; index avg `0.0201` n `27`; metal avg `-0.0229` n `21`; unknown avg `4.0024` n `1265`
- 1h: commodity avg `-0.022` n `13`; crypto_alt avg `-0.0917` n `239`; crypto_major avg `-0.3472` n `8`; equity avg `0.2069` n `168`; fx avg `-0.0384` n `6`; index avg `0.0357` n `27`; metal avg `0.1001` n `21`; unknown avg `3.4267` n `1241`
- 4h: commodity avg `0.1866` n `13`; crypto_alt avg `0.4268` n `239`; crypto_major avg `0.4805` n `8`; equity avg `1.3` n `168`; fx avg `-0.1112` n `6`; index avg `0.1533` n `27`; metal avg `0.076` n `21`; unknown avg `63.8049` n `1227`
- 24h: commodity avg `0.1766` n `13`; crypto_alt avg `0.8458` n `239`; crypto_major avg `1.5084` n `8`; equity avg `2.0083` n `168`; fx avg `-0.1243` n `6`; index avg `0.2868` n `27`; metal avg `0.1093` n `20`; unknown avg `192.641` n `964`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1457`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1356`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1194`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1161`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0691`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0628`, n `668`, weak_sample_signal
