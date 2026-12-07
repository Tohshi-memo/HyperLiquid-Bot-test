# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T20:52:42.613713+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0102` n `13`; crypto_alt avg `0.2519` n `240`; crypto_major avg `0.115` n `8`; equity avg `0.2852` n `169`; fx avg `0.0015` n `6`; index avg `0.0167` n `27`; metal avg `0.0183` n `21`; unknown avg `2.9402` n `1270`
- 1h: commodity avg `-0.0525` n `13`; crypto_alt avg `-0.0068` n `240`; crypto_major avg `-0.3182` n `8`; equity avg `0.2951` n `169`; fx avg `0.0023` n `6`; index avg `0.0113` n `27`; metal avg `0.1051` n `21`; unknown avg `9.5493` n `1240`
- 4h: commodity avg `-0.3594` n `13`; crypto_alt avg `0.7035` n `240`; crypto_major avg `0.018` n `8`; equity avg `0.0451` n `169`; fx avg `0.0061` n `6`; index avg `-0.0118` n `27`; metal avg `0.196` n `21`; unknown avg `11.6572` n `1228`
- 24h: commodity avg `-0.8903` n `13`; crypto_alt avg `0.2478` n `240`; crypto_major avg `-1.4765` n `8`; equity avg `-3.7367` n `169`; fx avg `-0.0665` n `6`; index avg `-0.3069` n `27`; metal avg `-0.3152` n `21`; unknown avg `384.319` n `1015`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1592`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1224`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1204`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1088`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1045`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1006`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0809`, n `668`, weak_sample_signal
