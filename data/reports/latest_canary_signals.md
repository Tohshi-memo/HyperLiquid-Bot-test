# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T00:07:29.270756+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0162` n `13`; crypto_alt avg `-0.0152` n `240`; crypto_major avg `0.0638` n `8`; equity avg `-0.0526` n `196`; fx avg `-0.038` n `6`; index avg `-0.0144` n `27`; metal avg `0.0355` n `21`; unknown avg `0.0936` n `1338`
- 1h: commodity avg `-0.0925` n `13`; crypto_alt avg `0.3286` n `240`; crypto_major avg `0.4018` n `8`; equity avg `0.0419` n `196`; fx avg `-0.04` n `6`; index avg `-0.0179` n `27`; metal avg `-0.0127` n `21`; unknown avg `-0.2732` n `1336`
- 4h: commodity avg `-0.0896` n `13`; crypto_alt avg `0.2559` n `240`; crypto_major avg `0.1963` n `8`; equity avg `0.507` n `196`; fx avg `-0.0446` n `6`; index avg `0.065` n `27`; metal avg `0.1253` n `21`; unknown avg `47.3832` n `1162`
- 24h: commodity avg `-0.783` n `13`; crypto_alt avg `-0.0955` n `240`; crypto_major avg `-0.9697` n `8`; equity avg `1.1881` n `196`; fx avg `-0.1212` n `6`; index avg `0.0986` n `27`; metal avg `0.2754` n `21`; unknown avg `1.743` n `1102`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1389`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1034`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.09`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
