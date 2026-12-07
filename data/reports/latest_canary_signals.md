# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T01:22:26.662090+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0234` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.1301` n `13`; crypto_alt avg `0.3938` n `240`; crypto_major avg `0.1783` n `8`; equity avg `0.4216` n `169`; fx avg `-0.0` n `6`; index avg `0.0511` n `27`; metal avg `-0.0273` n `21`; unknown avg `0.4023` n `1267`
- 1h: commodity avg `0.1287` n `13`; crypto_alt avg `-0.3435` n `240`; crypto_major avg `-0.927` n `8`; equity avg `-1.4127` n `169`; fx avg `0.0079` n `6`; index avg `-0.1915` n `27`; metal avg `-0.3378` n `21`; unknown avg `0.9382` n `1253`
- 4h: commodity avg `-0.0064` n `13`; crypto_alt avg `-0.4053` n `240`; crypto_major avg `-1.2313` n `8`; equity avg `-1.6926` n `169`; fx avg `-0.0465` n `6`; index avg `-0.2079` n `27`; metal avg `-0.0532` n `21`; unknown avg `138.0789` n `1207`
- 24h: commodity avg `0.0759` n `13`; crypto_alt avg `3.5536` n `240`; crypto_major avg `4.5821` n `8`; equity avg `-0.3865` n `169`; fx avg `-0.0255` n `6`; index avg `-0.0259` n `27`; metal avg `0.0902` n `21`; unknown avg `64.9263` n `1031`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.173`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1514`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1396`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1094`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0989`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0973`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0897`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
