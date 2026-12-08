# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T04:07:41.969729+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.7147` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0226` n `13`; crypto_alt avg `-0.0451` n `240`; crypto_major avg `-0.0114` n `8`; equity avg `-0.1023` n `169`; fx avg `0.0053` n `6`; index avg `-0.0129` n `27`; metal avg `-0.0328` n `21`; unknown avg `40.4655` n `1238`
- 1h: commodity avg `-0.0047` n `13`; crypto_alt avg `0.366` n `240`; crypto_major avg `0.635` n `8`; equity avg `0.011` n `169`; fx avg `0.0351` n `6`; index avg `-0.0183` n `27`; metal avg `0.0001` n `21`; unknown avg `0.5027` n `1240`
- 4h: commodity avg `0.066` n `13`; crypto_alt avg `0.5238` n `240`; crypto_major avg `-0.1042` n `8`; equity avg `1.6105` n `169`; fx avg `0.0766` n `6`; index avg `0.1893` n `27`; metal avg `0.0866` n `21`; unknown avg `0.4535` n `1250`
- 24h: commodity avg `-1.1313` n `13`; crypto_alt avg `0.5467` n `240`; crypto_major avg `-1.7749` n `8`; equity avg `2.2577` n `169`; fx avg `0.0846` n `6`; index avg `-0.0576` n `27`; metal avg `-0.1198` n `21`; unknown avg `419.0413` n `1002`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.142`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.126`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1232`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1147`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0864`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
