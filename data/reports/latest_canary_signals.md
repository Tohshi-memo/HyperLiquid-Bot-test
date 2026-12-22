# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T15:52:34.924368+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0057` n `13`; crypto_alt avg `0.1009` n `240`; crypto_major avg `0.0241` n `8`; equity avg `-0.0513` n `188`; fx avg `-0.0115` n `6`; index avg `0.0026` n `27`; metal avg `-0.0466` n `21`; unknown avg `0.3018` n `1366`
- 1h: commodity avg `0.0899` n `13`; crypto_alt avg `0.2238` n `240`; crypto_major avg `0.1858` n `8`; equity avg `0.1132` n `188`; fx avg `-0.0238` n `6`; index avg `0.0276` n `27`; metal avg `0.0562` n `21`; unknown avg `0.6045` n `1342`
- 4h: commodity avg `0.3263` n `13`; crypto_alt avg `-0.2765` n `240`; crypto_major avg `-0.0654` n `8`; equity avg `-0.3626` n `188`; fx avg `-0.008` n `6`; index avg `0.0157` n `27`; metal avg `0.2476` n `21`; unknown avg `-0.0715` n `1326`
- 24h: commodity avg `1.0071` n `13`; crypto_alt avg `-0.4755` n `240`; crypto_major avg `-0.2928` n `8`; equity avg `-2.3332` n `188`; fx avg `0.0465` n `6`; index avg `-0.2029` n `27`; metal avg `-0.1459` n `21`; unknown avg `0.6402` n `992`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1306`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1283`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.121`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0723`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0714`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0707`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0704`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0676`, n `668`, weak_sample_signal
