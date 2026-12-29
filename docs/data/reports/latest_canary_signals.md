# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T10:07:33.672374+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0086` n `13`; crypto_alt avg `-0.0586` n `240`; crypto_major avg `-0.0679` n `8`; equity avg `0.0523` n `206`; fx avg `0.0008` n `6`; index avg `0.0041` n `27`; metal avg `0.0829` n `21`; unknown avg `-0.0585` n `1383`
- 1h: commodity avg `-0.0083` n `13`; crypto_alt avg `0.0631` n `240`; crypto_major avg `-0.1461` n `8`; equity avg `-0.2052` n `206`; fx avg `-0.0196` n `6`; index avg `-0.0189` n `27`; metal avg `-0.004` n `21`; unknown avg `-0.2264` n `1385`
- 4h: commodity avg `0.066` n `13`; crypto_alt avg `0.006` n `240`; crypto_major avg `-0.7367` n `8`; equity avg `-0.2956` n `206`; fx avg `0.0179` n `6`; index avg `-0.0404` n `27`; metal avg `0.2357` n `21`; unknown avg `0.6721` n `1328`
- 24h: commodity avg `-0.33` n `13`; crypto_alt avg `1.6722` n `240`; crypto_major avg `0.5782` n `8`; equity avg `1.4947` n `206`; fx avg `-0.1395` n `6`; index avg `0.1218` n `27`; metal avg `0.5859` n `21`; unknown avg `2.9575` n `1040`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1316`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1177`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1134`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1056`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.091`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
