# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T11:23:00.096549+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0687` n `13`; crypto_alt avg `-0.0961` n `240`; crypto_major avg `-0.0759` n `8`; equity avg `0.0434` n `198`; fx avg `0.0004` n `6`; index avg `0.0016` n `27`; metal avg `-0.012` n `21`; unknown avg `-0.196` n `1368`
- 1h: commodity avg `0.1152` n `13`; crypto_alt avg `-0.1764` n `240`; crypto_major avg `-0.2715` n `8`; equity avg `-0.037` n `198`; fx avg `0.0106` n `6`; index avg `-0.0011` n `27`; metal avg `-0.0209` n `21`; unknown avg `-0.2617` n `1344`
- 4h: commodity avg `0.0458` n `13`; crypto_alt avg `0.7949` n `240`; crypto_major avg `0.3709` n `8`; equity avg `0.3329` n `198`; fx avg `-0.0092` n `6`; index avg `0.0054` n `27`; metal avg `-0.066` n `21`; unknown avg `267.7693` n `1304`
- 24h: commodity avg `-0.2479` n `13`; crypto_alt avg `2.2308` n `240`; crypto_major avg `2.1799` n `8`; equity avg `2.003` n `197`; fx avg `-0.0027` n `6`; index avg `0.112` n `27`; metal avg `0.5519` n `21`; unknown avg `24.4802` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1235`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1222`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0971`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
