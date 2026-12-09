# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T14:37:31.336707+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.47` - Polymarket crypto volume is unusually high.
- 1h_crypto_equity_divergence: score `-1.9545` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `1.6973` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.1561` n `13`; crypto_alt avg `0.2906` n `240`; crypto_major avg `0.2712` n `8`; equity avg `1.3605` n `169`; fx avg `0.0061` n `6`; index avg `0.1045` n `27`; metal avg `0.0262` n `21`; unknown avg `26.6844` n `1268`
- 1h: commodity avg `0.3034` n `13`; crypto_alt avg `-0.1889` n `240`; crypto_major avg `-0.4182` n `8`; equity avg `1.5363` n `169`; fx avg `0.0167` n `6`; index avg `0.1311` n `27`; metal avg `0.0149` n `21`; unknown avg `69.422` n `1258`
- 4h: commodity avg `0.3467` n `13`; crypto_alt avg `1.0677` n `240`; crypto_major avg `1.8764` n `8`; equity avg `2.6282` n `169`; fx avg `0.0529` n `6`; index avg `0.2224` n `27`; metal avg `0.1791` n `21`; unknown avg `80.9089` n `1246`
- 24h: commodity avg `0.1815` n `13`; crypto_alt avg `-0.4527` n `240`; crypto_major avg `2.9446` n `8`; equity avg `1.3558` n `169`; fx avg `0.1671` n `6`; index avg `0.1086` n `27`; metal avg `0.0821` n `21`; unknown avg `5.1708` n `1082`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1886`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1386`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1231`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0998`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal
