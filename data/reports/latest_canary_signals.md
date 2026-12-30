# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T03:52:34.977957+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0083` n `13`; crypto_alt avg `-0.2014` n `240`; crypto_major avg `-0.2453` n `8`; equity avg `-0.0358` n `206`; fx avg `-0.0106` n `6`; index avg `-0.005` n `27`; metal avg `-0.0174` n `21`; unknown avg `1.0646` n `1510`
- 1h: commodity avg `-0.0582` n `13`; crypto_alt avg `-0.2755` n `240`; crypto_major avg `-0.3007` n `8`; equity avg `-0.0621` n `206`; fx avg `-0.0272` n `6`; index avg `0.0061` n `27`; metal avg `-0.0856` n `21`; unknown avg `0.0519` n `1482`
- 4h: commodity avg `-0.0435` n `13`; crypto_alt avg `-0.0773` n `240`; crypto_major avg `-0.0886` n `8`; equity avg `0.1422` n `206`; fx avg `0.0396` n `6`; index avg `0.0527` n `27`; metal avg `-0.0218` n `21`; unknown avg `216.2449` n `1464`
- 24h: commodity avg `-0.5498` n `13`; crypto_alt avg `-1.3182` n `240`; crypto_major avg `-2.6708` n `8`; equity avg `-1.6396` n `206`; fx avg `-0.1223` n `6`; index avg `-0.091` n `27`; metal avg `-0.5817` n `21`; unknown avg `2.2316` n `1094`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1481`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1337`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1296`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1185`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0999`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
