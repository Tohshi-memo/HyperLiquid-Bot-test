# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T15:37:36.230660+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.027` n `13`; crypto_alt avg `0.2129` n `240`; crypto_major avg `0.447` n `8`; equity avg `0.1944` n `206`; fx avg `-0.0021` n `6`; index avg `0.0163` n `27`; metal avg `-0.0148` n `21`; unknown avg `2.0134` n `1410`
- 1h: commodity avg `0.0224` n `13`; crypto_alt avg `-0.1477` n `240`; crypto_major avg `-0.1057` n `8`; equity avg `-0.4645` n `206`; fx avg `-0.0126` n `6`; index avg `-0.0473` n `27`; metal avg `-0.1721` n `21`; unknown avg `-0.0324` n `1376`
- 4h: commodity avg `0.1261` n `13`; crypto_alt avg `-0.1133` n `240`; crypto_major avg `-0.1607` n `8`; equity avg `-0.0507` n `206`; fx avg `-0.0286` n `6`; index avg `-0.0276` n `27`; metal avg `-0.4242` n `21`; unknown avg `1.24` n `1361`
- 24h: commodity avg `0.1243` n `13`; crypto_alt avg `0.8211` n `240`; crypto_major avg `-0.5819` n `8`; equity avg `0.5768` n `206`; fx avg `-0.0583` n `6`; index avg `0.0247` n `27`; metal avg `-0.0219` n `21`; unknown avg `1.2596` n `1100`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1329`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1323`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1229`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1156`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1087`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0908`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.075`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0749`, n `668`, weak_sample_signal
