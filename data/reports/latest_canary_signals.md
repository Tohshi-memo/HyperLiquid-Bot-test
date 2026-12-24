# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T14:22:33.014526+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0652` n `13`; crypto_alt avg `0.1248` n `240`; crypto_major avg `0.0163` n `8`; equity avg `0.0545` n `198`; fx avg `0.0011` n `6`; index avg `0.0048` n `27`; metal avg `-0.0259` n `21`; unknown avg `0.2446` n `1366`
- 1h: commodity avg `-0.1239` n `13`; crypto_alt avg `0.0698` n `240`; crypto_major avg `-0.0796` n `8`; equity avg `0.0647` n `198`; fx avg `0.0082` n `6`; index avg `0.009` n `27`; metal avg `-0.0007` n `21`; unknown avg `2.6508` n `1346`
- 4h: commodity avg `-0.2223` n `13`; crypto_alt avg `0.2813` n `240`; crypto_major avg `0.0469` n `8`; equity avg `-0.0508` n `198`; fx avg `0.0331` n `6`; index avg `0.0195` n `27`; metal avg `-0.086` n `21`; unknown avg `1.0169` n `1334`
- 24h: commodity avg `-0.4515` n `13`; crypto_alt avg `3.0237` n `240`; crypto_major avg `3.239` n `8`; equity avg `2.4803` n `197`; fx avg `0.0403` n `6`; index avg `0.1937` n `27`; metal avg `0.7253` n `21`; unknown avg `26.4795` n `1073`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1292`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1277`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1067`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1041`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
