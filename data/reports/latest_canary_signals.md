# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T10:22:29.869153+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.9233` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.8591` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0091` n `13`; crypto_alt avg `-0.3759` n `238`; crypto_major avg `-0.4147` n `8`; equity avg `-0.1075` n `151`; fx avg `-0.0107` n `6`; index avg `-0.0109` n `27`; metal avg `-0.017` n `20`; unknown avg `-0.1179` n `1256`
- 1h: commodity avg `-0.0156` n `13`; crypto_alt avg `-0.7663` n `239`; crypto_major avg `-0.6905` n `8`; equity avg `-0.2096` n `168`; fx avg `-0.0012` n `6`; index avg `-0.0208` n `27`; metal avg `-0.0462` n `20`; unknown avg `241.76` n `1174`
- 4h: commodity avg `-0.0521` n `13`; crypto_alt avg `-1.6202` n `239`; crypto_major avg `-1.9996` n `8`; equity avg `-0.7709` n `168`; fx avg `0.0056` n `6`; index avg `-0.0763` n `27`; metal avg `-0.1405` n `20`; unknown avg `246.9979` n `1156`
- 24h: commodity avg `0.0459` n `13`; crypto_alt avg `-3.2671` n `239`; crypto_major avg `-1.9538` n `8`; equity avg `-0.1343` n `168`; fx avg `0.0013` n `6`; index avg `0.0096` n `27`; metal avg `-0.1054` n `20`; unknown avg `51.5507` n `1075`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1455`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1159`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0993`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0616`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0584`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0563`, n `668`, weak_sample_signal
