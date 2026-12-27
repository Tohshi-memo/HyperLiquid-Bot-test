# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T02:22:45.646212+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0112` n `13`; crypto_alt avg `-0.2555` n `240`; crypto_major avg `-0.3157` n `8`; equity avg `-0.0636` n `206`; fx avg `-0.0008` n `6`; index avg `-0.0044` n `27`; metal avg `0.0002` n `21`; unknown avg `1.6604` n `1371`
- 1h: commodity avg `-0.0039` n `13`; crypto_alt avg `-0.1512` n `240`; crypto_major avg `-0.3233` n `8`; equity avg `-0.0282` n `206`; fx avg `-0.0103` n `6`; index avg `-0.0047` n `27`; metal avg `0.0019` n `21`; unknown avg `0.327` n `1349`
- 4h: commodity avg `-0.0546` n `13`; crypto_alt avg `-0.2133` n `240`; crypto_major avg `-0.0621` n `8`; equity avg `0.0852` n `206`; fx avg `-0.027` n `6`; index avg `0.0006` n `27`; metal avg `0.0128` n `21`; unknown avg `-0.3476` n `1317`
- 24h: commodity avg `-0.0819` n `13`; crypto_alt avg `-1.7678` n `240`; crypto_major avg `-1.5163` n `8`; equity avg `0.3185` n `203`; fx avg `-0.0232` n `6`; index avg `-0.015` n `27`; metal avg `0.0026` n `21`; unknown avg `102.1404` n `1073`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1151`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1102`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0966`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0925`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
