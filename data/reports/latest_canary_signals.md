# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T03:37:49.671528+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0208` n `13`; crypto_alt avg `0.0156` n `240`; crypto_major avg `-0.0184` n `8`; equity avg `-0.118` n `196`; fx avg `0.0134` n `6`; index avg `-0.0112` n `27`; metal avg `0.0475` n `21`; unknown avg `0.6577` n `1367`
- 1h: commodity avg `-0.0251` n `13`; crypto_alt avg `-0.0188` n `240`; crypto_major avg `-0.137` n `8`; equity avg `0.0498` n `196`; fx avg `0.0276` n `6`; index avg `0.0059` n `27`; metal avg `0.1365` n `21`; unknown avg `1.6238` n `1349`
- 4h: commodity avg `-0.0895` n `13`; crypto_alt avg `-0.0743` n `240`; crypto_major avg `0.0634` n `8`; equity avg `-0.3997` n `196`; fx avg `0.0471` n `6`; index avg `-0.0676` n `27`; metal avg `0.1683` n `21`; unknown avg `0.0533` n `1334`
- 24h: commodity avg `-0.705` n `13`; crypto_alt avg `1.3575` n `240`; crypto_major avg `0.9894` n `8`; equity avg `1.9991` n `196`; fx avg `-0.0118` n `6`; index avg `0.175` n `27`; metal avg `0.6083` n `21`; unknown avg `3.3889` n `1102`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1289`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1086`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0966`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0715`, n `668`, weak_sample_signal
