# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T14:07:33.719340+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0654` n `13`; crypto_alt avg `-0.221` n `240`; crypto_major avg `-0.4594` n `8`; equity avg `-0.493` n `169`; fx avg `-0.0124` n `6`; index avg `-0.0287` n `27`; metal avg `0.0575` n `21`; unknown avg `-0.0153` n `1247`
- 1h: commodity avg `-0.0653` n `13`; crypto_alt avg `0.1635` n `240`; crypto_major avg `0.2607` n `8`; equity avg `0.1611` n `169`; fx avg `0.0205` n `6`; index avg `0.0163` n `27`; metal avg `0.6661` n `21`; unknown avg `164.0652` n `1253`
- 4h: commodity avg `-0.2736` n `13`; crypto_alt avg `0.8684` n `240`; crypto_major avg `1.6902` n `8`; equity avg `0.6816` n `169`; fx avg `0.0143` n `6`; index avg `0.0827` n `27`; metal avg `0.7771` n `21`; unknown avg `2.4089` n `1221`
- 24h: commodity avg `-0.5869` n `13`; crypto_alt avg `-1.2541` n `240`; crypto_major avg `-0.4278` n `8`; equity avg `-0.3305` n `169`; fx avg `0.0065` n `6`; index avg `-0.1423` n `27`; metal avg `-0.1695` n `21`; unknown avg `159.4372` n `1091`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1052`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0896`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.066`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0573`, n `668`, weak_sample_signal
