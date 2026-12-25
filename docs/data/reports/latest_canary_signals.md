# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T12:52:29.837868+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0049` n `13`; crypto_alt avg `-0.1437` n `240`; crypto_major avg `-0.1505` n `8`; equity avg `-0.0155` n `198`; fx avg `0.0003` n `6`; index avg `-0.0014` n `27`; metal avg `0.0014` n `21`; unknown avg `1.9293` n `1370`
- 1h: commodity avg `0.1526` n `13`; crypto_alt avg `-0.1256` n `240`; crypto_major avg `-0.0121` n `8`; equity avg `0.0088` n `198`; fx avg `-0.0131` n `6`; index avg `-0.0024` n `27`; metal avg `0.0316` n `21`; unknown avg `1.1475` n `1338`
- 4h: commodity avg `0.1195` n `13`; crypto_alt avg `0.0589` n `240`; crypto_major avg `0.3885` n `8`; equity avg `0.1241` n `198`; fx avg `-0.0341` n `6`; index avg `0.021` n `27`; metal avg `0.0426` n `21`; unknown avg `1.5358` n `1326`
- 24h: commodity avg `-0.122` n `13`; crypto_alt avg `1.4565` n `240`; crypto_major avg `2.3826` n `8`; equity avg `0.335` n `198`; fx avg `-0.0089` n `6`; index avg `-0.0076` n `27`; metal avg `0.117` n `21`; unknown avg `0.3855` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0777`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0656`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0599`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
