# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T02:52:33.298049+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0112` n `13`; crypto_alt avg `0.1331` n `240`; crypto_major avg `0.0962` n `8`; equity avg `0.03` n `206`; fx avg `0.0008` n `6`; index avg `0.0001` n `27`; metal avg `0.0002` n `21`; unknown avg `0.4321` n `1369`
- 1h: commodity avg `-0.0092` n `13`; crypto_alt avg `-0.1339` n `240`; crypto_major avg `-0.2595` n `8`; equity avg `-0.0229` n `206`; fx avg `-0.0122` n `6`; index avg `-0.0036` n `27`; metal avg `0.0023` n `21`; unknown avg `0.039` n `1349`
- 4h: commodity avg `-0.0627` n `13`; crypto_alt avg `-0.2163` n `240`; crypto_major avg `-0.2032` n `8`; equity avg `0.0233` n `206`; fx avg `-0.0416` n `6`; index avg `-0.0034` n `27`; metal avg `0.0124` n `21`; unknown avg `-0.1385` n `1319`
- 24h: commodity avg `-0.0715` n `13`; crypto_alt avg `-1.4344` n `240`; crypto_major avg `-0.8634` n `8`; equity avg `0.4973` n `203`; fx avg `-0.0359` n `6`; index avg `-0.013` n `27`; metal avg `0.0187` n `21`; unknown avg `102.2482` n `1071`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0956`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0819`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
