# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T10:37:27.193171+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.63` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `1.6627` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `1.6546` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0177` n `13`; crypto_alt avg `-0.3572` n `240`; crypto_major avg `-0.4082` n `8`; equity avg `-0.1912` n `169`; fx avg `-0.0021` n `6`; index avg `-0.0197` n `27`; metal avg `-0.0168` n `21`; unknown avg `0.839` n `1270`
- 1h: commodity avg `0.0527` n `13`; crypto_alt avg `0.2032` n `240`; crypto_major avg `0.6608` n `8`; equity avg `-0.0105` n `169`; fx avg `0.019` n `6`; index avg `-0.0188` n `27`; metal avg `-0.0243` n `21`; unknown avg `22.6424` n `1254`
- 4h: commodity avg `-0.1586` n `13`; crypto_alt avg `0.5576` n `240`; crypto_major avg `1.7983` n `8`; equity avg `0.1356` n `169`; fx avg `0.0532` n `6`; index avg `0.0076` n `27`; metal avg `0.1437` n `21`; unknown avg `67.523` n `1150`
- 24h: commodity avg `-0.3468` n `13`; crypto_alt avg `-1.6723` n `240`; crypto_major avg `0.9245` n `8`; equity avg `-1.8389` n `169`; fx avg `0.1227` n `6`; index avg `-0.1226` n `27`; metal avg `-0.135` n `21`; unknown avg `0.686` n `1080`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1048`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0707`, n `668`, weak_sample_signal
