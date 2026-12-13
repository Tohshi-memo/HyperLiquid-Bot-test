# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T05:22:37.440004+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0137` n `13`; crypto_alt avg `0.0569` n `240`; crypto_major avg `-0.0284` n `8`; equity avg `-0.0411` n `169`; fx avg `0.0` n `6`; index avg `-0.0034` n `27`; metal avg `-0.0065` n `21`; unknown avg `6.1319` n `1272`
- 1h: commodity avg `0.0233` n `13`; crypto_alt avg `0.7456` n `240`; crypto_major avg `0.8717` n `8`; equity avg `0.3053` n `169`; fx avg `0.0067` n `6`; index avg `0.0313` n `27`; metal avg `0.0299` n `21`; unknown avg `1.0829` n `1260`
- 4h: commodity avg `0.0326` n `13`; crypto_alt avg `0.5507` n `240`; crypto_major avg `1.4265` n `8`; equity avg `0.4294` n `169`; fx avg `0.0005` n `6`; index avg `0.0361` n `27`; metal avg `0.0327` n `21`; unknown avg `0.6884` n `1242`
- 24h: commodity avg `0.0805` n `13`; crypto_alt avg `0.4272` n `240`; crypto_major avg `1.3514` n `8`; equity avg `0.6417` n `169`; fx avg `0.0139` n `6`; index avg `0.0436` n `27`; metal avg `0.0459` n `21`; unknown avg `111.0192` n `1091`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1548`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1367`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1068`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1023`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0952`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
