# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T18:02:47.357250+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2184` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.017` n `13`; crypto_alt avg `-0.255` n `240`; crypto_major avg `-0.1154` n `8`; equity avg `0.104` n `206`; fx avg `-0.0011` n `6`; index avg `0.012` n `27`; metal avg `0.0215` n `21`; unknown avg `0.0835` n `1483`
- 1h: commodity avg `0.1068` n `13`; crypto_alt avg `-0.3619` n `240`; crypto_major avg `-0.5434` n `8`; equity avg `-0.1061` n `206`; fx avg `0.007` n `6`; index avg `-0.0011` n `27`; metal avg `-0.0101` n `21`; unknown avg `3.3683` n `1483`
- 4h: commodity avg `-0.1647` n `13`; crypto_alt avg `-1.2713` n `240`; crypto_major avg `-1.3906` n `8`; equity avg `-1.498` n `206`; fx avg `-0.0048` n `6`; index avg `-0.1722` n `27`; metal avg `-0.3362` n `21`; unknown avg `127.1112` n `1450`
- 24h: commodity avg `-0.7568` n `13`; crypto_alt avg `1.5066` n `240`; crypto_major avg `0.059` n `8`; equity avg `-1.179` n `206`; fx avg `-0.0617` n `6`; index avg `-0.1189` n `27`; metal avg `-0.3404` n `21`; unknown avg `1.5221` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1777`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1648`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1352`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1276`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1215`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.094`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
