# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T11:37:26.885715+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `72.23` - News risk is high; compare crypto drawdown vs metal/index behavior.
- 4h_index_leads_crypto: score `1.2305` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.004` n `13`; crypto_alt avg `-0.2409` n `240`; crypto_major avg `-0.105` n `8`; equity avg `-0.1521` n `169`; fx avg `-0.0009` n `6`; index avg `-0.003` n `27`; metal avg `-0.0056` n `21`; unknown avg `0.2418` n `1276`
- 1h: commodity avg `0.0005` n `13`; crypto_alt avg `-0.0131` n `240`; crypto_major avg `-0.0402` n `8`; equity avg `-0.2054` n `169`; fx avg `-0.0012` n `6`; index avg `-0.0104` n `27`; metal avg `0.0004` n `21`; unknown avg `0.3407` n `1258`
- 4h: commodity avg `-0.0075` n `13`; crypto_alt avg `-0.7065` n `240`; crypto_major avg `-1.2573` n `8`; equity avg `-0.518` n `169`; fx avg `-0.0039` n `6`; index avg `-0.0268` n `27`; metal avg `-0.0114` n `21`; unknown avg `2.0325` n `1222`
- 24h: commodity avg `0.0826` n `13`; crypto_alt avg `0.6188` n `240`; crypto_major avg `0.2467` n `8`; equity avg `0.1029` n `169`; fx avg `0.0149` n `6`; index avg `0.0123` n `27`; metal avg `0.0323` n `21`; unknown avg `113.3253` n `1087`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1509`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1506`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1175`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1174`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1055`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
