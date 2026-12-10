# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T12:07:41.306601+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0657` n `13`; crypto_alt avg `0.1077` n `240`; crypto_major avg `0.119` n `8`; equity avg `-0.2009` n `169`; fx avg `-0.014` n `6`; index avg `-0.0142` n `27`; metal avg `0.0096` n `21`; unknown avg `0.7056` n `1240`
- 1h: commodity avg `0.2286` n `13`; crypto_alt avg `0.4064` n `240`; crypto_major avg `0.6972` n `8`; equity avg `-0.0806` n `169`; fx avg `-0.0287` n `6`; index avg `-0.0035` n `27`; metal avg `0.0521` n `21`; unknown avg `0.9206` n `1246`
- 4h: commodity avg `0.2289` n `13`; crypto_alt avg `-0.8671` n `240`; crypto_major avg `-0.4549` n `8`; equity avg `-0.0258` n `169`; fx avg `0.0184` n `6`; index avg `0.0034` n `27`; metal avg `0.1153` n `21`; unknown avg `32.6282` n `1218`
- 24h: commodity avg `-0.0706` n `13`; crypto_alt avg `1.5781` n `240`; crypto_major avg `0.5461` n `8`; equity avg `2.4128` n `169`; fx avg `-0.0424` n `6`; index avg `0.1277` n `27`; metal avg `0.0329` n `21`; unknown avg `79.8807` n `1068`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1435`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0883`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0582`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0543`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0532`, n `668`, weak_sample_signal
