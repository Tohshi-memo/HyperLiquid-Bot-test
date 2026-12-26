# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T02:22:29.000633+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0191` n `13`; crypto_alt avg `0.0564` n `240`; crypto_major avg `0.0261` n `8`; equity avg `0.0028` n `198`; fx avg `0.0015` n `6`; index avg `0.0029` n `27`; metal avg `-0.0017` n `21`; unknown avg `0.0197` n `1374`
- 1h: commodity avg `-0.0191` n `13`; crypto_alt avg `-0.1131` n `240`; crypto_major avg `-0.157` n `8`; equity avg `0.0007` n `198`; fx avg `0.0064` n `6`; index avg `0.0025` n `27`; metal avg `0.0204` n `21`; unknown avg `3.1702` n `1354`
- 4h: commodity avg `-0.1053` n `13`; crypto_alt avg `0.343` n `240`; crypto_major avg `-0.4695` n `8`; equity avg `-0.0324` n `198`; fx avg `0.0278` n `6`; index avg `-0.0004` n `27`; metal avg `-0.0315` n `21`; unknown avg `132.487` n `1288`
- 24h: commodity avg `0.0656` n `13`; crypto_alt avg `0.4326` n `240`; crypto_major avg `0.2255` n `8`; equity avg `-0.3254` n `198`; fx avg `0.0146` n `6`; index avg `-0.0444` n `27`; metal avg `0.0614` n `21`; unknown avg `161.3099` n `1072`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0863`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.072`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0697`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0685`, n `668`, weak_sample_signal
