# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T00:22:37.147759+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.04` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.006` n `13`; crypto_alt avg `-0.0897` n `240`; crypto_major avg `0.0363` n `8`; equity avg `-0.0216` n `206`; fx avg `0.0009` n `6`; index avg `-0.0001` n `27`; metal avg `-0.0054` n `21`; unknown avg `0.6867` n `1400`
- 1h: commodity avg `0.1026` n `13`; crypto_alt avg `0.2393` n `240`; crypto_major avg `0.2169` n `8`; equity avg `0.0758` n `206`; fx avg `-0.0031` n `6`; index avg `-0.0041` n `27`; metal avg `0.0663` n `21`; unknown avg `0.5704` n `1356`
- 4h: commodity avg `-0.1761` n `13`; crypto_alt avg `0.7922` n `240`; crypto_major avg `0.5662` n `8`; equity avg `0.3316` n `206`; fx avg `-0.0152` n `6`; index avg `0.0228` n `27`; metal avg `0.0735` n `21`; unknown avg `0.7939` n `1178`
- 24h: commodity avg `-0.4595` n `13`; crypto_alt avg `-1.0384` n `240`; crypto_major avg `-0.7255` n `8`; equity avg `-0.3575` n `206`; fx avg `0.0128` n `6`; index avg `0.052` n `27`; metal avg `-0.1551` n `21`; unknown avg `342.0133` n `935`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.133`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1199`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1024`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0976`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
