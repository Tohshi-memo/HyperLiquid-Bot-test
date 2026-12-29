# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T18:22:37.384896+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.5846` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-1.5056` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.2327` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0241` n `13`; crypto_alt avg `-0.3809` n `240`; crypto_major avg `-0.3926` n `8`; equity avg `-0.0958` n `206`; fx avg `0.0101` n `6`; index avg `-0.0089` n `27`; metal avg `0.001` n `21`; unknown avg `1.8924` n `1412`
- 1h: commodity avg `-0.0677` n `13`; crypto_alt avg `-1.2266` n `240`; crypto_major avg `-1.6078` n `8`; equity avg `-0.3863` n `206`; fx avg `-0.0106` n `6`; index avg `-0.0232` n `27`; metal avg `-0.1022` n `21`; unknown avg `22.7544` n `1380`
- 4h: commodity avg `-0.2014` n `13`; crypto_alt avg `-0.9661` n `240`; crypto_major avg `-1.3127` n `8`; equity avg `-1.0227` n `206`; fx avg `-0.1352` n `6`; index avg `-0.08` n `27`; metal avg `-0.4392` n `21`; unknown avg `16.1253` n `1364`
- 24h: commodity avg `-0.1746` n `13`; crypto_alt avg `0.3428` n `240`; crypto_major avg `-1.6948` n `8`; equity avg `-0.1479` n `206`; fx avg `-0.167` n `6`; index avg `-0.0221` n `27`; metal avg `-0.1205` n `21`; unknown avg `146.826` n `1132`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1375`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1324`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1319`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1157`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1143`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1035`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.101`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
