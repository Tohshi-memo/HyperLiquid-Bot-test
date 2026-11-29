# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T22:37:26.241468+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.962` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.9199` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0065` n `13`; crypto_alt avg `-0.2042` n `239`; crypto_major avg `-0.1316` n `8`; equity avg `-0.0651` n `168`; fx avg `0.0039` n `6`; index avg `-0.0029` n `27`; metal avg `-0.019` n `21`; unknown avg `0.0979` n `1247`
- 1h: commodity avg `-0.0156` n `13`; crypto_alt avg `-0.2519` n `239`; crypto_major avg `-0.1295` n `8`; equity avg `-0.2052` n `168`; fx avg `0.0232` n `6`; index avg `-0.0042` n `27`; metal avg `-0.0246` n `21`; unknown avg `2.1839` n `1219`
- 4h: commodity avg `-0.0407` n `13`; crypto_alt avg `-1.8867` n `239`; crypto_major avg `-2.0295` n `8`; equity avg `-0.8` n `168`; fx avg `0.0293` n `6`; index avg `-0.0675` n `27`; metal avg `-0.1096` n `20`; unknown avg `3.2647` n `1173`
- 24h: commodity avg `-0.1566` n `13`; crypto_alt avg `-0.873` n `239`; crypto_major avg `-0.2176` n `8`; equity avg `0.9191` n `168`; fx avg `0.0477` n `6`; index avg `0.1309` n `27`; metal avg `-0.0788` n `20`; unknown avg `125.7522` n `1014`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1521`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1485`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1239`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1218`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0624`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0619`, n `668`, weak_sample_signal
