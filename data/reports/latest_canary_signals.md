# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T19:37:33.976741+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0012` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0489` n `13`; crypto_alt avg `-0.1212` n `240`; crypto_major avg `-0.1182` n `8`; equity avg `-0.1411` n `206`; fx avg `-0.013` n `6`; index avg `-0.0151` n `27`; metal avg `-0.051` n `21`; unknown avg `7.398` n `1505`
- 1h: commodity avg `-0.199` n `13`; crypto_alt avg `-0.6761` n `240`; crypto_major avg `-0.4989` n `8`; equity avg `-0.5033` n `206`; fx avg `-0.0131` n `6`; index avg `-0.0535` n `27`; metal avg `-0.0062` n `21`; unknown avg `8.993` n `1477`
- 4h: commodity avg `-0.2373` n `13`; crypto_alt avg `-1.5712` n `240`; crypto_major avg `-1.1063` n `8`; equity avg `-0.8629` n `206`; fx avg `-0.0414` n `6`; index avg `-0.1051` n `27`; metal avg `-0.1592` n `21`; unknown avg `59.9795` n `1444`
- 24h: commodity avg `-0.8141` n `13`; crypto_alt avg `1.2335` n `240`; crypto_major avg `0.2121` n `8`; equity avg `-1.186` n `206`; fx avg `-0.075` n `6`; index avg `-0.1482` n `27`; metal avg `-0.1472` n `21`; unknown avg `2.7204` n `1164`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.195`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1803`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1352`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1302`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.124`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1137`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0985`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.095`, n `668`, weak_sample_signal
