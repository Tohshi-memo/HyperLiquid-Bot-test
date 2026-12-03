# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T18:52:44.670500+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.5749` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.298` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0514` n `13`; crypto_alt avg `0.0643` n `240`; crypto_major avg `-0.1295` n `8`; equity avg `0.1592` n `169`; fx avg `0.009` n `6`; index avg `0.007` n `27`; metal avg `0.0048` n `21`; unknown avg `1.339` n `1267`
- 1h: commodity avg `0.0802` n `13`; crypto_alt avg `-0.9748` n `240`; crypto_major avg `-1.3554` n `8`; equity avg `-0.7086` n `169`; fx avg `0.0202` n `6`; index avg `-0.0574` n `27`; metal avg `0.0074` n `21`; unknown avg `129.5808` n `1253`
- 4h: commodity avg `0.2744` n `13`; crypto_alt avg `-1.3237` n `240`; crypto_major avg `-0.2463` n `8`; equity avg `1.3286` n `169`; fx avg `0.0088` n `6`; index avg `0.1208` n `27`; metal avg `-0.0259` n `21`; unknown avg `137.9494` n `1227`
- 24h: commodity avg `-0.4108` n `13`; crypto_alt avg `-3.6638` n `240`; crypto_major avg `-6.3394` n `8`; equity avg `2.1438` n `169`; fx avg `-0.1637` n `6`; index avg `0.1808` n `27`; metal avg `0.5532` n `21`; unknown avg `163.3496` n `1004`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.116`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0573`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `0.0471`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0468`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0466`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0425`, n `668`, weak_sample_signal
