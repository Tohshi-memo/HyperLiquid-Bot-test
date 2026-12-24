# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T10:22:33.112703+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0228` n `13`; crypto_alt avg `-0.1444` n `240`; crypto_major avg `-0.1033` n `8`; equity avg `0.0501` n `198`; fx avg `-0.0045` n `6`; index avg `0.0041` n `27`; metal avg `0.0005` n `21`; unknown avg `0.3042` n `1364`
- 1h: commodity avg `0.0927` n `13`; crypto_alt avg `0.2908` n `240`; crypto_major avg `0.0222` n `8`; equity avg `0.1776` n `198`; fx avg `0.0174` n `6`; index avg `0.0228` n `27`; metal avg `-0.0757` n `21`; unknown avg `-0.5785` n `1348`
- 4h: commodity avg `-0.0595` n `13`; crypto_alt avg `0.966` n `240`; crypto_major avg `0.5774` n `8`; equity avg `0.4038` n `198`; fx avg `-0.006` n `6`; index avg `-0.0083` n `27`; metal avg `-0.1269` n `21`; unknown avg `5.3036` n `1288`
- 24h: commodity avg `-0.3335` n `13`; crypto_alt avg `2.1184` n `240`; crypto_major avg `2.2413` n `8`; equity avg `1.9562` n `197`; fx avg `-0.0506` n `6`; index avg `0.1163` n `27`; metal avg `0.6345` n `21`; unknown avg `24.322` n `1073`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1351`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1229`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1042`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1001`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0901`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
