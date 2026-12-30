# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T18:07:34.845244+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1043` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0094` n `13`; crypto_alt avg `-0.1894` n `240`; crypto_major avg `-0.0045` n `8`; equity avg `0.0811` n `206`; fx avg `-0.0004` n `6`; index avg `0.007` n `27`; metal avg `0.0156` n `21`; unknown avg `-0.003` n `1481`
- 1h: commodity avg `0.0991` n `13`; crypto_alt avg `-0.2962` n `240`; crypto_major avg `-0.433` n `8`; equity avg `-0.1289` n `206`; fx avg `0.0077` n `6`; index avg `-0.0061` n `27`; metal avg `-0.0159` n `21`; unknown avg `3.1118` n `1483`
- 4h: commodity avg `-0.1724` n `13`; crypto_alt avg `-1.2084` n `240`; crypto_major avg `-1.2814` n `8`; equity avg `-1.52` n `206`; fx avg `-0.0041` n `6`; index avg `-0.1771` n `27`; metal avg `-0.342` n `21`; unknown avg `10.5807` n `1448`
- 24h: commodity avg `-0.7642` n `13`; crypto_alt avg `1.5691` n `240`; crypto_major avg `0.1701` n `8`; equity avg `-1.201` n `206`; fx avg `-0.0609` n `6`; index avg `-0.1239` n `27`; metal avg `-0.3461` n `21`; unknown avg `1.5372` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1776`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1647`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1353`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1277`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1214`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.099`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0986`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.0847`, n `668`, weak_sample_signal
