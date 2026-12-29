# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T17:52:32.311142+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0777` n `13`; crypto_alt avg `-0.281` n `240`; crypto_major avg `-0.6509` n `8`; equity avg `0.0271` n `206`; fx avg `-0.0217` n `6`; index avg `0.0092` n `27`; metal avg `-0.0326` n `21`; unknown avg `9.6706` n `1406`
- 1h: commodity avg `-0.1255` n `13`; crypto_alt avg `-0.1479` n `240`; crypto_major avg `-0.7438` n `8`; equity avg `-0.2119` n `206`; fx avg `-0.0288` n `6`; index avg `-0.0171` n `27`; metal avg `-0.0845` n `21`; unknown avg `10.8791` n `1378`
- 4h: commodity avg `-0.1608` n `13`; crypto_alt avg `-0.3872` n `240`; crypto_major avg `-0.6568` n `8`; equity avg `-0.6341` n `206`; fx avg `-0.1273` n `6`; index avg `-0.0485` n `27`; metal avg `-0.4308` n `21`; unknown avg `7.2462` n `1364`
- 24h: commodity avg `-0.1021` n `13`; crypto_alt avg `1.2461` n `240`; crypto_major avg `-1.0595` n `8`; equity avg `0.2329` n `206`; fx avg `-0.1663` n `6`; index avg `0.011` n `27`; metal avg `-0.0634` n `21`; unknown avg `4.5838` n `1130`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1397`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1305`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.129`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1138`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1113`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1034`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1006`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
