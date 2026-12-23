# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T10:22:42.805180+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0492` n `13`; crypto_alt avg `-0.0671` n `240`; crypto_major avg `0.1009` n `8`; equity avg `0.1099` n `188`; fx avg `0.0023` n `6`; index avg `0.0035` n `27`; metal avg `0.0129` n `21`; unknown avg `0.7502` n `1374`
- 1h: commodity avg `-0.1328` n `13`; crypto_alt avg `-0.0659` n `240`; crypto_major avg `-0.0002` n `8`; equity avg `0.0511` n `188`; fx avg `-0.0087` n `6`; index avg `-0.0137` n `27`; metal avg `0.036` n `21`; unknown avg `53.2468` n `1354`
- 4h: commodity avg `-0.5369` n `13`; crypto_alt avg `0.6558` n `240`; crypto_major avg `0.3867` n `8`; equity avg `0.7381` n `188`; fx avg `0.0432` n `6`; index avg `0.0724` n `27`; metal avg `0.2719` n `21`; unknown avg `3.0797` n `1296`
- 24h: commodity avg `-0.5122` n `13`; crypto_alt avg `1.832` n `240`; crypto_major avg `2.7752` n `8`; equity avg `0.0604` n `188`; fx avg `-0.015` n `6`; index avg `0.0811` n `27`; metal avg `0.2549` n `21`; unknown avg `4.0722` n `1024`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1791`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0767`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0692`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0599`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0526`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0506`, n `668`, weak_sample_signal
