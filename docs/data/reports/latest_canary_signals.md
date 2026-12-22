# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T14:22:40.831620+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0181` n `13`; crypto_alt avg `0.018` n `240`; crypto_major avg `-0.0906` n `8`; equity avg `0.0302` n `188`; fx avg `0.0019` n `6`; index avg `0.0096` n `27`; metal avg `0.0429` n `21`; unknown avg `0.2257` n `1366`
- 1h: commodity avg `-0.0036` n `13`; crypto_alt avg `0.2811` n `240`; crypto_major avg `0.4198` n `8`; equity avg `0.5409` n `188`; fx avg `-0.0069` n `6`; index avg `0.0685` n `27`; metal avg `0.0397` n `21`; unknown avg `168.516` n `1342`
- 4h: commodity avg `0.3469` n `13`; crypto_alt avg `-0.2886` n `240`; crypto_major avg `-0.0258` n `8`; equity avg `-0.0846` n `188`; fx avg `0.0194` n `6`; index avg `-0.0015` n `27`; metal avg `-0.0045` n `21`; unknown avg `-0.0074` n `1224`
- 24h: commodity avg `0.8581` n `13`; crypto_alt avg `-1.1381` n `240`; crypto_major avg `-0.4903` n `8`; equity avg `-2.8644` n `187`; fx avg `0.0472` n `6`; index avg `-0.2592` n `27`; metal avg `-0.3831` n `21`; unknown avg `0.0096` n `992`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1009`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0729`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.072`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0656`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0634`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0573`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0567`, n `668`, weak_sample_signal
