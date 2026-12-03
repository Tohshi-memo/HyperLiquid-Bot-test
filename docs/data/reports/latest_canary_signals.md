# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T22:07:30.777155+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.14` - Polymarket crypto volume is unusually high.
- 1h_crypto_metal_divergence: score `2.0316` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_metal_divergence: score `1.7981` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `1.6652` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_equity_divergence: score `1.6363` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.003` n `13`; crypto_alt avg `-0.1133` n `240`; crypto_major avg `0.1343` n `8`; equity avg `0.0243` n `169`; fx avg `-0.0017` n `6`; index avg `-0.0002` n `27`; metal avg `0.0296` n `21`; unknown avg `38.3655` n `1241`
- 1h: commodity avg `0.0132` n `13`; crypto_alt avg `1.3219` n `240`; crypto_major avg `2.0009` n `8`; equity avg `0.3357` n `169`; fx avg `0.0065` n `6`; index avg `0.0173` n `27`; metal avg `-0.0307` n `21`; unknown avg `62.6607` n `1249`
- 4h: commodity avg `-0.1692` n `13`; crypto_alt avg `0.9187` n `240`; crypto_major avg `1.6515` n `8`; equity avg `0.0152` n `169`; fx avg `0.0007` n `6`; index avg `0.0166` n `27`; metal avg `-0.1466` n `21`; unknown avg `274.1179` n `1219`
- 24h: commodity avg `-0.4385` n `13`; crypto_alt avg `-2.3932` n `240`; crypto_major avg `-3.9587` n `8`; equity avg `2.9504` n `169`; fx avg `-0.1651` n `6`; index avg `0.2793` n `27`; metal avg `0.4027` n `21`; unknown avg `204.9032` n `1020`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1008`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0608`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0578`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.055`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0518`, n `668`, weak_sample_signal
