# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T06:51:31.005684+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.28` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0628` n `13`; crypto_alt avg `-0.071` n `240`; crypto_major avg `0.0304` n `8`; equity avg `0.0238` n `169`; fx avg `-0.0098` n `6`; index avg `-0.0007` n `27`; metal avg `0.0134` n `21`; unknown avg `39.6304` n `1274`
- 1h: commodity avg `-0.0895` n `13`; crypto_alt avg `-0.019` n `240`; crypto_major avg `0.041` n `8`; equity avg `-0.0183` n `169`; fx avg `0.0006` n `6`; index avg `0.0052` n `27`; metal avg `-0.0227` n `21`; unknown avg `0.6896` n `1232`
- 4h: commodity avg `-0.0448` n `13`; crypto_alt avg `-0.2363` n `240`; crypto_major avg `0.2866` n `8`; equity avg `-0.2574` n `169`; fx avg `0.0234` n `6`; index avg `-0.0341` n `27`; metal avg `0.0788` n `21`; unknown avg `0.0921` n `1216`
- 24h: commodity avg `0.0837` n `13`; crypto_alt avg `-2.0301` n `240`; crypto_major avg `-1.0561` n `8`; equity avg `-2.4767` n `169`; fx avg `0.0602` n `6`; index avg `-0.1733` n `27`; metal avg `-0.3895` n `21`; unknown avg `1.2797` n `1082`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1307`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1289`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1135`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1115`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1032`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0937`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
