# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T04:07:41.214236+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0022` n `13`; crypto_alt avg `0.0891` n `240`; crypto_major avg `0.146` n `8`; equity avg `0.025` n `206`; fx avg `-0.0005` n `6`; index avg `0.0006` n `27`; metal avg `0.0031` n `21`; unknown avg `0.1785` n `1323`
- 1h: commodity avg `-0.0035` n `13`; crypto_alt avg `0.1469` n `240`; crypto_major avg `0.3459` n `8`; equity avg `0.0905` n `206`; fx avg `-0.0116` n `6`; index avg `0.0032` n `27`; metal avg `0.0074` n `21`; unknown avg `1.8102` n `1223`
- 4h: commodity avg `-0.0397` n `13`; crypto_alt avg `-0.0821` n `240`; crypto_major avg `0.0145` n `8`; equity avg `0.0826` n `206`; fx avg `-0.0213` n `6`; index avg `-0.0` n `27`; metal avg `0.0414` n `21`; unknown avg `0.0435` n `1211`
- 24h: commodity avg `-0.0669` n `13`; crypto_alt avg `-0.5153` n `240`; crypto_major avg `0.6676` n `8`; equity avg `0.7718` n `203`; fx avg `-0.0472` n `6`; index avg `0.0009` n `27`; metal avg `0.0488` n `21`; unknown avg `0.385` n `1023`

## Correlations

- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1185`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1167`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1019`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0936`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0778`, n `668`, weak_sample_signal
