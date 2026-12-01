# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T10:37:33.579895+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0036` n `13`; crypto_alt avg `-0.0262` n `239`; crypto_major avg `-0.0357` n `8`; equity avg `0.2431` n `168`; fx avg `0.0063` n `6`; index avg `0.0203` n `27`; metal avg `0.0149` n `21`; unknown avg `1.2953` n `1267`
- 1h: commodity avg `0.0728` n `13`; crypto_alt avg `-0.1557` n `239`; crypto_major avg `-0.145` n `8`; equity avg `0.4647` n `168`; fx avg `0.0269` n `6`; index avg `0.0291` n `27`; metal avg `0.0116` n `21`; unknown avg `0.5442` n `1261`
- 4h: commodity avg `-0.0178` n `13`; crypto_alt avg `0.4234` n `239`; crypto_major avg `0.6984` n `8`; equity avg `1.3609` n `168`; fx avg `0.0996` n `6`; index avg `0.091` n `27`; metal avg `0.2287` n `21`; unknown avg `2.9878` n `1235`
- 24h: commodity avg `-0.1604` n `13`; crypto_alt avg `2.3901` n `239`; crypto_major avg `2.3879` n `8`; equity avg `2.3924` n `168`; fx avg `0.0274` n `6`; index avg `0.1714` n `27`; metal avg `0.0004` n `21`; unknown avg `47.4246` n `1067`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1007`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0718`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0622`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0544`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0512`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0474`, n `668`, weak_sample_signal
