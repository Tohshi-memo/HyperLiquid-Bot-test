# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T18:52:40.416086+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3416` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0176` n `13`; crypto_alt avg `-0.0603` n `240`; crypto_major avg `-0.009` n `8`; equity avg `0.0849` n `206`; fx avg `0.0055` n `6`; index avg `0.0044` n `27`; metal avg `-0.0206` n `21`; unknown avg `1.2163` n `1382`
- 1h: commodity avg `-0.1323` n `13`; crypto_alt avg `-0.5357` n `240`; crypto_major avg `-0.4007` n `8`; equity avg `-0.325` n `206`; fx avg `-0.0033` n `6`; index avg `-0.0329` n `27`; metal avg `-0.0529` n `21`; unknown avg `9.3508` n `1354`
- 4h: commodity avg `-0.4064` n `13`; crypto_alt avg `-1.0124` n `240`; crypto_major avg `-1.4227` n `8`; equity avg `-1.092` n `206`; fx avg `-0.1123` n `6`; index avg `-0.0811` n `27`; metal avg `-0.38` n `21`; unknown avg `18.893` n `1336`
- 24h: commodity avg `-0.2941` n `13`; crypto_alt avg `0.5177` n `240`; crypto_major avg `-1.3859` n `8`; equity avg `-0.5127` n `206`; fx avg `-0.1717` n `6`; index avg `-0.0602` n `27`; metal avg `-0.155` n `21`; unknown avg `2.0492` n `1116`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1348`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1341`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1319`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1029`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
