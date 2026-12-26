# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T18:36:30.604971+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0009` n `13`; crypto_alt avg `0.087` n `240`; crypto_major avg `0.0767` n `8`; equity avg `0.0035` n `206`; fx avg `0.0` n `6`; index avg `-0.0009` n `27`; metal avg `0.0025` n `21`; unknown avg `1.4355` n `1361`
- 1h: commodity avg `0.0156` n `13`; crypto_alt avg `0.1509` n `240`; crypto_major avg `0.3864` n `8`; equity avg `-0.0679` n `206`; fx avg `-0.0012` n `6`; index avg `-0.0032` n `27`; metal avg `-0.0017` n `21`; unknown avg `2.9832` n `1309`
- 4h: commodity avg `0.0262` n `13`; crypto_alt avg `-0.1` n `240`; crypto_major avg `0.3125` n `8`; equity avg `0.0491` n `203`; fx avg `0.0092` n `6`; index avg `-0.0037` n `27`; metal avg `0.0006` n `21`; unknown avg `0.1065` n `1283`
- 24h: commodity avg `-0.0228` n `13`; crypto_alt avg `-0.1338` n `240`; crypto_major avg `-0.0994` n `8`; equity avg `-0.0862` n `203`; fx avg `0.0534` n `6`; index avg `-0.0083` n `27`; metal avg `-0.0208` n `21`; unknown avg `117.1058` n `991`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
