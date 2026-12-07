# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T13:07:32.649616+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.576` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.3148` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.2748` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.065` n `13`; crypto_alt avg `0.0148` n `240`; crypto_major avg `0.012` n `8`; equity avg `-0.0481` n `169`; fx avg `-0.002` n `6`; index avg `-0.0037` n `27`; metal avg `0.0384` n `21`; unknown avg `0.0253` n `1248`
- 1h: commodity avg `0.0345` n `13`; crypto_alt avg `-0.7127` n `240`; crypto_major avg `-0.7911` n `8`; equity avg `-0.9217` n `169`; fx avg `-0.0306` n `6`; index avg `-0.0776` n `27`; metal avg `-0.0598` n `21`; unknown avg `0.8003` n `1248`
- 4h: commodity avg `-0.3715` n `13`; crypto_alt avg `-1.8439` n `240`; crypto_major avg `-2.6863` n `8`; equity avg `-1.6082` n `169`; fx avg `-0.0179` n `6`; index avg `-0.1103` n `27`; metal avg `-0.4115` n `21`; unknown avg `0.514` n `1240`
- 24h: commodity avg `-0.2807` n `13`; crypto_alt avg `0.1035` n `240`; crypto_major avg `-0.4312` n `8`; equity avg `-2.0488` n `169`; fx avg `-0.0809` n `6`; index avg `-0.111` n `27`; metal avg `-0.3051` n `21`; unknown avg `-0.051` n `1023`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.137`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1068`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1024`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0977`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0886`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
