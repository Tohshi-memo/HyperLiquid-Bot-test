# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T17:53:08.531608+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.7114` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.6752` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `0.0534` n `13`; crypto_alt avg `0.164` n `240`; crypto_major avg `0.2153` n `8`; equity avg `0.2356` n `169`; fx avg `-0.0047` n `6`; index avg `0.0184` n `27`; metal avg `0.0287` n `21`; unknown avg `0.0949` n `1263`
- 1h: commodity avg `-0.1477` n `13`; crypto_alt avg `-0.4036` n `240`; crypto_major avg `-0.8849` n `8`; equity avg `0.1445` n `169`; fx avg `-0.0347` n `6`; index avg `0.0132` n `27`; metal avg `0.0709` n `21`; unknown avg `-0.1478` n `1239`
- 4h: commodity avg `0.1084` n `13`; crypto_alt avg `1.3828` n `240`; crypto_major avg `2.7836` n `8`; equity avg `3.1996` n `169`; fx avg `-0.0113` n `6`; index avg `0.2566` n `27`; metal avg `0.0722` n `21`; unknown avg `6.4068` n `1227`
- 24h: commodity avg `-0.2494` n `13`; crypto_alt avg `-3.0789` n `240`; crypto_major avg `-5.2865` n `8`; equity avg `2.7899` n `169`; fx avg `-0.1804` n `6`; index avg `0.2213` n `27`; metal avg `0.599` n `21`; unknown avg `165.8941` n `994`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1154`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0579`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0573`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0515`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0484`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0478`, n `668`, weak_sample_signal
