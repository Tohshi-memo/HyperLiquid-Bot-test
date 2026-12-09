# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T07:22:31.822385+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.42` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `1.7933` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.6699` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.1011` n `13`; crypto_alt avg `0.8399` n `240`; crypto_major avg `1.1116` n `8`; equity avg `0.2747` n `169`; fx avg `0.0156` n `6`; index avg `0.0207` n `27`; metal avg `0.0919` n `21`; unknown avg `10.0981` n `1272`
- 1h: commodity avg `0.0481` n `13`; crypto_alt avg `0.6885` n `240`; crypto_major avg `1.1735` n `8`; equity avg `0.3058` n `169`; fx avg `0.0153` n `6`; index avg `0.0247` n `27`; metal avg `0.0548` n `21`; unknown avg `71.3314` n `1258`
- 4h: commodity avg `0.037` n `13`; crypto_alt avg `0.7482` n `240`; crypto_major avg `1.8083` n `8`; equity avg `0.1384` n `169`; fx avg `0.0483` n `6`; index avg `-0.0155` n `27`; metal avg `0.015` n `21`; unknown avg `2.1568` n `1216`
- 24h: commodity avg `0.2139` n `13`; crypto_alt avg `-0.6023` n `240`; crypto_major avg `1.1044` n `8`; equity avg `-2.0896` n `169`; fx avg `0.0847` n `6`; index avg `-0.1424` n `27`; metal avg `-0.3022` n `21`; unknown avg `52.5554` n `1082`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1353`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1238`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1123`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0934`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0873`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
