# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T08:52:28.623162+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0471` n `13`; crypto_alt avg `0.1972` n `240`; crypto_major avg `0.0687` n `8`; equity avg `-0.0233` n `206`; fx avg `0.0123` n `6`; index avg `-0.012` n `27`; metal avg `0.0271` n `21`; unknown avg `9.4571` n `1407`
- 1h: commodity avg `0.1079` n `13`; crypto_alt avg `0.2132` n `240`; crypto_major avg `0.0697` n `8`; equity avg `0.0437` n `206`; fx avg `0.0343` n `6`; index avg `-0.0073` n `27`; metal avg `0.2002` n `21`; unknown avg `5.0094` n `1340`
- 4h: commodity avg `0.0452` n `13`; crypto_alt avg `-0.3111` n `240`; crypto_major avg `-0.8975` n `8`; equity avg `0.0682` n `206`; fx avg `0.0041` n `6`; index avg `0.0267` n `27`; metal avg `0.304` n `21`; unknown avg `1.5685` n `1310`
- 24h: commodity avg `-0.1959` n `13`; crypto_alt avg `1.7761` n `240`; crypto_major avg `0.8531` n `8`; equity avg `1.8291` n `206`; fx avg `-0.1042` n `6`; index avg `0.1672` n `27`; metal avg `0.5753` n `21`; unknown avg `4.8364` n `1028`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.134`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1325`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1174`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.115`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1016`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
