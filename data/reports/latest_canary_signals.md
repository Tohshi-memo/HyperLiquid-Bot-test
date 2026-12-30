# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T18:52:51.773414+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3868` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0186` n `13`; crypto_alt avg `-0.159` n `240`; crypto_major avg `-0.1031` n `8`; equity avg `-0.0943` n `206`; fx avg `-0.0067` n `6`; index avg `-0.0093` n `27`; metal avg `0.0191` n `21`; unknown avg `0.5256` n `1511`
- 1h: commodity avg `-0.0313` n `13`; crypto_alt avg `-0.4864` n `240`; crypto_major avg `-0.0502` n `8`; equity avg `0.0356` n `206`; fx avg `-0.0129` n `6`; index avg `-0.0065` n `27`; metal avg `0.0999` n `21`; unknown avg `0.2107` n `1479`
- 4h: commodity avg `-0.1132` n `13`; crypto_alt avg `-1.6973` n `240`; crypto_major avg `-1.5243` n `8`; equity avg `-1.2065` n `206`; fx avg `-0.0222` n `6`; index avg `-0.1375` n `27`; metal avg `-0.2511` n `21`; unknown avg `9.1537` n `1446`
- 24h: commodity avg `-0.6814` n `13`; crypto_alt avg `1.4585` n `240`; crypto_major avg `0.2797` n `8`; equity avg `-1.0796` n `206`; fx avg `-0.0785` n `6`; index avg `-0.1136` n `27`; metal avg `-0.2258` n `21`; unknown avg `2.0589` n `1146`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1878`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1743`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1331`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1304`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1261`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1059`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0999`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
