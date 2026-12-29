# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T11:52:36.738858+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1305` n `13`; crypto_alt avg `0.0492` n `240`; crypto_major avg `-0.098` n `8`; equity avg `-0.0903` n `206`; fx avg `-0.0023` n `6`; index avg `-0.0127` n `27`; metal avg `-0.0275` n `21`; unknown avg `1.1036` n `1405`
- 1h: commodity avg `-0.0623` n `13`; crypto_alt avg `0.1129` n `240`; crypto_major avg `-0.1399` n `8`; equity avg `-0.1585` n `206`; fx avg `0.0181` n `6`; index avg `-0.0239` n `27`; metal avg `-0.0434` n `21`; unknown avg `0.5081` n `1381`
- 4h: commodity avg `-0.0245` n `13`; crypto_alt avg `-0.149` n `240`; crypto_major avg `-0.7939` n `8`; equity avg `-0.5181` n `206`; fx avg `0.0818` n `6`; index avg `-0.0653` n `27`; metal avg `-0.0048` n `21`; unknown avg `5.9429` n `1328`
- 24h: commodity avg `-0.5272` n `13`; crypto_alt avg `1.1584` n `240`; crypto_major avg `-0.016` n `8`; equity avg `1.2305` n `206`; fx avg `-0.0544` n `6`; index avg `0.1208` n `27`; metal avg `0.4038` n `21`; unknown avg `181.9788` n `1104`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1306`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1238`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1117`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1017`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0908`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0723`, n `668`, weak_sample_signal
