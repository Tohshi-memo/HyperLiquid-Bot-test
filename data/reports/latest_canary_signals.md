# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T19:52:35.931997+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0408` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0326` n `13`; crypto_alt avg `0.1953` n `240`; crypto_major avg `0.26` n `8`; equity avg `0.1677` n `206`; fx avg `0.0066` n `6`; index avg `0.0202` n `27`; metal avg `-0.0056` n `21`; unknown avg `0.3254` n `1507`
- 1h: commodity avg `-0.1482` n `13`; crypto_alt avg `-0.3242` n `240`; crypto_major avg `-0.1376` n `8`; equity avg `-0.2434` n `206`; fx avg `0.0002` n `6`; index avg `-0.0241` n `27`; metal avg `-0.031` n `21`; unknown avg `3.419` n `1479`
- 4h: commodity avg `-0.2087` n `13`; crypto_alt avg `-1.5575` n `240`; crypto_major avg `-1.1434` n `8`; equity avg `-0.9331` n `206`; fx avg `-0.0483` n `6`; index avg `-0.1026` n `27`; metal avg `-0.1878` n `21`; unknown avg `48.2938` n `1450`
- 24h: commodity avg `-0.7555` n `13`; crypto_alt avg `1.3192` n `240`; crypto_major avg `0.4401` n `8`; equity avg `-1.0913` n `206`; fx avg `-0.0691` n `6`; index avg `-0.1363` n `27`; metal avg `-0.1961` n `21`; unknown avg `2.1844` n `1164`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1953`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1804`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.135`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1308`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1245`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1157`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1137`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0989`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.0984`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
