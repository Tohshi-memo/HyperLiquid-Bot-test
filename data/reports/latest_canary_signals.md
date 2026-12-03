# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T22:37:30.616237+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `3.2629` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `3.2575` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `2.3474` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.13` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0035` n `13`; crypto_alt avg `0.3572` n `240`; crypto_major avg `0.1715` n `8`; equity avg `0.0318` n `169`; fx avg `-0.0031` n `6`; index avg `0.0039` n `27`; metal avg `-0.0075` n `21`; unknown avg `-0.1107` n `1265`
- 1h: commodity avg `-0.0155` n `13`; crypto_alt avg `0.9177` n `240`; crypto_major avg `1.1987` n `8`; equity avg `0.2302` n `169`; fx avg `0.016` n `6`; index avg `0.0179` n `27`; metal avg `0.0191` n `21`; unknown avg `18.7557` n `1251`
- 4h: commodity avg `-0.1331` n `13`; crypto_alt avg `2.5196` n `240`; crypto_major avg `3.1244` n `8`; equity avg `0.777` n `169`; fx avg `0.0054` n `6`; index avg `0.0908` n `27`; metal avg `-0.1385` n `21`; unknown avg `8.4117` n `1221`
- 24h: commodity avg `-0.4623` n `13`; crypto_alt avg `-1.3347` n `240`; crypto_major avg `-2.9238` n `8`; equity avg `3.2495` n `169`; fx avg `-0.1738` n `6`; index avg `0.314` n `27`; metal avg `0.3986` n `21`; unknown avg `422.2544` n `1024`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1014`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0685`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0632`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0579`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0576`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0531`, n `668`, weak_sample_signal
