# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T22:22:32.587682+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0121` n `13`; crypto_alt avg `0.0314` n `240`; crypto_major avg `0.0416` n `8`; equity avg `-0.0425` n `170`; fx avg `-0.002` n `6`; index avg `-0.0037` n `27`; metal avg `-0.0013` n `21`; unknown avg `0.2715` n `1285`
- 1h: commodity avg `0.0202` n `13`; crypto_alt avg `-0.391` n `240`; crypto_major avg `-0.4404` n `8`; equity avg `-0.1524` n `170`; fx avg `-0.0381` n `6`; index avg `-0.0122` n `27`; metal avg `-0.0025` n `21`; unknown avg `0.1056` n `1251`
- 4h: commodity avg `-0.0211` n `13`; crypto_alt avg `-0.5702` n `240`; crypto_major avg `-0.3772` n `8`; equity avg `-0.0781` n `170`; fx avg `-0.042` n `6`; index avg `-0.0064` n `27`; metal avg `-0.0029` n `21`; unknown avg `219.1802` n `1097`
- 24h: commodity avg `-0.0077` n `13`; crypto_alt avg `-2.1583` n `240`; crypto_major avg `-1.0844` n `8`; equity avg `-0.4707` n `170`; fx avg `-0.047` n `6`; index avg `-0.0291` n `27`; metal avg `-0.0202` n `21`; unknown avg `-0.3605` n `1020`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0901`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0719`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0716`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0703`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0637`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0562`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.053`, n `668`, weak_sample_signal
