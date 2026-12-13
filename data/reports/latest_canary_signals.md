# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T21:52:26.477027+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0355` n `13`; crypto_alt avg `-0.0567` n `240`; crypto_major avg `-0.0715` n `8`; equity avg `-0.007` n `169`; fx avg `-0.0015` n `6`; index avg `0.0048` n `27`; metal avg `0.0032` n `21`; unknown avg `-0.0368` n `1275`
- 1h: commodity avg `-0.0174` n `13`; crypto_alt avg `-0.3532` n `240`; crypto_major avg `-0.1741` n `8`; equity avg `0.0332` n `169`; fx avg `0.0184` n `6`; index avg `0.0077` n `27`; metal avg `-0.0096` n `21`; unknown avg `-0.1799` n `1239`
- 4h: commodity avg `0.013` n `13`; crypto_alt avg `-0.0687` n `240`; crypto_major avg `0.0313` n `8`; equity avg `0.0674` n `169`; fx avg `0.0264` n `6`; index avg `0.0155` n `27`; metal avg `-0.0116` n `21`; unknown avg `-0.2254` n `1215`
- 24h: commodity avg `0.0049` n `13`; crypto_alt avg `-0.1462` n `240`; crypto_major avg `0.6066` n `8`; equity avg `0.1901` n `169`; fx avg `0.02` n `6`; index avg `0.0292` n `27`; metal avg `0.0069` n `21`; unknown avg `0.9876` n `1082`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1458`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1451`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1285`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1079`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1033`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0962`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
