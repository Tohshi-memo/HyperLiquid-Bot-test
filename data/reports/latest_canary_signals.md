# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T21:07:31.199474+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.25` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `1.6356` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0073` n `13`; crypto_alt avg `-0.0111` n `240`; crypto_major avg `-0.0244` n `8`; equity avg `-0.0566` n `169`; fx avg `-0.0056` n `6`; index avg `-0.0167` n `27`; metal avg `-0.0424` n `21`; unknown avg `41.4671` n `1228`
- 1h: commodity avg `0.0407` n `13`; crypto_alt avg `-0.2383` n `240`; crypto_major avg `-0.4194` n `8`; equity avg `-0.0959` n `169`; fx avg `0.0023` n `6`; index avg `-0.024` n `27`; metal avg `-0.0459` n `21`; unknown avg `3.5077` n `1213`
- 4h: commodity avg `0.024` n `13`; crypto_alt avg `0.7223` n `240`; crypto_major avg `1.6442` n `8`; equity avg `0.7922` n `169`; fx avg `0.001` n `6`; index avg `0.078` n `27`; metal avg `0.0086` n `21`; unknown avg `3.4133` n `1206`
- 24h: commodity avg `0.2271` n `13`; crypto_alt avg `0.6196` n `240`; crypto_major avg `0.1098` n `8`; equity avg `4.6519` n `169`; fx avg `0.1326` n `6`; index avg `0.1525` n `27`; metal avg `-0.2311` n `21`; unknown avg `0.9747` n `1120`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1384`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1374`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0863`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
